# CAML (Capital Allowances and Machine Learning)

## Background
Within tax there's a concept of tax depreciation, where a taxpayer gets tax relief for the assets that it buys. In the UK this is called capital allowances, and it works by looking at the type of asset bought and then putting it in a category or "pool". The pool that it's in then determines how much tax relief an asset gets, ranging from a full up front deduction, down to 6% per year. 

Because of this range, and the benefit to accelerating this tax relief, reviewing capital allowance categorisations can be a valuable part of a tax advisor's work for a client - but clients can buy hundreds or even thousands of assets in a year which each need to individually categorised. For a lot of tax advisers they'll use some excel filters and maybe a couple of if/then formulae to churn through some of the similar stuff (e.g. all of the iphones or laptops) but then still need to work line by line reading the description and assigning it a category based on their knowledge of the rules and their experience. Various 3rd party rule based tools are on the market which look for keywords, and EY even trained a machine learning model about 10 years ago to do much of the heavy lifting. 

As a novice to machine learning, with an existing knowledge of capital allowances and an awareness that ML could be a solution, this seemed a great way to get started. 

## The problem
Take an input of a list of fixed asset addition names/descriptions e.g. "Conveyor belt motor", "new fire door for warehouse", "Ford Transit" - including realistic unhelpful descriptions like "new asset" and "invoice 001234" and categorise into the correct capital allowances treatment or identify those where additional information is required.   

## The data
My first problem was data. This is a personal experiment so using any kind of data that my employer might have was immediately off the table - not to mention how painful extracting it all may have been. 

Searches of a few different dataset libraries were also fruitless. I briefly thought that UK local authorities might publish the data, but this was a single council that gave enough detail over a few hundred with the others aggregating at the level of "cars", "computers", etc - not the sort of data you practically see in the real world - and a few hundred lines of data wasn't going to be enough.

I could have done my best to individually create a fictional set of data by hand but that would have taken a lot of time and effort to find full model names and specs of different items and then present them in different levels of accuracy. 

The solution I concluded on was to use a small-ish LLM (GPT 5.4 mini) to produce a lot (c.500,000+) of different asset names as a synthetic data set. 

The requirements of the dataset were that it reflected the types of information typically provided by clients to their tax advisers. Key attributes were therefore: 
- There was a sufficiently wide range of assets - a tool that could accurately distinguish the tax treatment between different agricultural assets but has no idea what to do with assets in a datacentre would be of limited use to a tax adviser. 
- There was limited repetition - whilst in the real world a lot of fixed asset additions tend to be similar (e.g. iPhones, laptops, vans), the level of certainty to categorising these assets would have diminishing returns with real world style repetition at the cost of breadth, especially given the size of the dataset.
- The dataset was sufficiently broad across the end categories - there's no point having a dataset that has 99% of its contents as assets within one category and the remaining 1% spread across the other 5 - intuitively (and I'm sure there's some mathematical evidence behind this) that would mean there's likely to be insufficient training data for at least some of those other 4 classes. 
- The was some ambiguity in the data set - client data is never perfect. I've lost count of the number of fixed asset additions lists I've seen with "Invoice 123456 per John Smith - £250k" or similarly unhelpful descriptions that give no detail at all about the nature of the assets, or large projects where hundreds of assets might be grouped together such as "Office fitout - 10 Downing Street" which is also of limited help when the tax rules need to go to the level of the individual items.

###Creating the dataset
After establishing the key criteria that the dataset needed to meet, I set about generating the dataset. 

I used GPT5.4 to create a list of c.1,700 different asset categories ranging from ceramic kilns to maritime navigation aids. This then acted as a seeding list that I used with GPT5.4nano to iterate through that list and, for each category, produce 200 assets that fell into each category. It turns out that GPT5.4nano wasn't very good at counting and this was the origination of our 500k of asset descriptions. Fundamentally, it didn't matter if the asset descriptions produced were perfectly accurate, across a sufficiently large dataset key words were highly likely to be included, even if the manufacturer name or model number were fabricated.  

###Labelling the dataset
Great - now I have 500k asset descriptions, none of which have been classified. I took a range of approaches to labelling the assets manually based on my experience with these types of commercial exercises:
1) Starting at line 1 and proceeding for a few hundred lines until I got bored
2) Looking for keywords such as "replacement", "repair" or "asbestos" which give a very strong indication of the classification
3) Using some of the seed data, which was carried over into the dataset, as a filter where the category gave a strong indication of the classification e.g. computer equipment.
4) Creating fresh data, this time having an LLM iterate over those same 1700 categories 10 at a time. The LLM was prompted with a detailed description of the nature of the assets that would fall into the three main capital allowances categories and asked to create an additional 3 descriptions for each CA's category for each industry (i.e. 9 assets per industry). After an initial trial the approach seemed effective and was continued with the asset descriptions and their classification retained. I then went through and reviewed the output line by line for accuracy of tax treatment.
5) For the three smaller CA's categories I asked ChatGPT to produce indicative lists of a few hundred assets for each - given their narrow scope I figured this was likely to be sufficient.   

## Classification
When looking at the classification problem, we now had 35,540 labelled descriptions as our training set, spread across 5 categories (Main pool, special rate, SBA, Revenue and non-qualifying), with 539,177+ unlabelled descriptions available for testing later. Each of the assets also had its seed category - these are not typically present in real world scenarios (or at least never that specific) and so this part of the data was excluded from the training and testing. 

For training, we used 80% of the labelled data, with the remaining 20% used for testing. The 80% was formed based on 80% of each of the outcome classification - e.g. of the 740 asset descriptions labelled as "non-qualifying" 592 went into the training set, and 148 were retained for testing. 

### TF-IDF
For each asset, the TF-IDF model looks at:
- The frequency of a given word across the whole training set - the more frequent the word, the lower its weight as it is considered more generic and therefore carries less value to the prediction outcome
- The frequency of a given word across an individual description - the more it is used the more important.

Intuitively this can make sense in certain scenarios where a data set is perhaps less information dense, however with a fixed asset listing there are rarely filler words (such as the, and, etc that you may see in written prose) with each word typically there with a degree of importance. Similarly words are unlikely to be repeated within a given description. Words such as "replacement" or "repair" which are likely to be key to determining that an item would qualify for relief as a "revenue" item - they are common English words and therefore likely to be repeated a lot within a dataset, diluting their weight by popularity in the training set, and are unlikely to appear multiple times in a description. 

The weights produced by the TF-IDF model were then used in further analyses.

### Naive Bayes
Using the weight provided from the TF-IDF model, the Naive Bayes model predicts how likely a given description is to fall into a given category, based on the frequency of each of the component words occurring in descriptions matched to that category in the training set. E.g. if "replacement" turned up in 80% of asset descriptions classified as revenue, and "roof" turned up in 20% of revenue asset descriptions, the probability of "replacement roof" being revenue would be 0.16 (0.8*0.2). This calculation would then be performed for each of the other categories and the resulting calculation that gave the highest probability would be the most likely classification.   

### Logistic regression


## Risks in the data
Within the data, and capital allowances more generally, for most businesses a lot of their spend is "plant and machinery" that would all fall into the same category of "main pool"- think of things like computers, production line and packaging machinery, vans and trucks etc. This means that there's a good chance that if the model guessed "main pool" all the time, it would probably have a good accuracy rate. 
