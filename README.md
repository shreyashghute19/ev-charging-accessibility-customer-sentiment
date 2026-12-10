# ⚡ EV Charging Accessibility & Customer Sentiment in Ireland

### 🌍 A Geospatial and NLP-Based Analysis of Hospitality Businesses Near EV Charging Stations

---

## 📌 Project Overview

As electric vehicle (EV) adoption continues to grow, charging stops are becoming an important part of the travel experience. However, finding a nearby charging station is only one part of the journey. EV travellers may also want to know which cafés and restaurants are nearby and what kind of customer experience they can expect.

This project combines **Geospatial Analysis and Natural Language Processing (NLP)** to investigate the accessibility of hospitality businesses around public EV charging stations and understand customer sentiment towards those businesses across the Republic of Ireland and Northern Ireland.

By combining geographical proximity with customer review analysis, the project aims to generate insights that can support better-informed charging-stop decisions and help hospitality businesses identify opportunities to improve customer experience.

## 🎯 Business Problem

EV travellers can identify charging stations and nearby hospitality businesses through existing mapping platforms. However, geographical proximity alone does not necessarily indicate the quality of the customer experience.

Our project investigates how geographical accessibility and customer sentiment can be analysed together to provide a more complete understanding of hospitality options around EV charging locations.

### ❓ Research Question

To what extent are geographical proximity and the availability of public EV charging stations associated with customer sentiment towards nearby cafés and restaurants across Ireland?

## 🎯 Project Objectives

- ⚡ Identify public EV charging stations across Ireland and Northern Ireland.
- 📍 Locate nearby cafés and restaurants around charging stations.
- 📏 Calculate geographical distances between charging stations and hospitality businesses.
- 💬 Collect and analyse customer reviews using NLP techniques.
- 🧠 Classify customer reviews into positive, negative and neutral sentiment.
- 🔎 Examine customer sentiment across different aspects of the hospitality experience.
- 💡 Explore how geographical accessibility and customer sentiment can provide useful business insights.

## 📊 Dataset Overview

The project combines geographical, business and customer review data.

| Dataset component | Records / coverage |
|---|---:|
| ⚡ EV charging stations | 591 |
| 🔗 Station–business relationships | 3,469 |
| 💬 Customer reviews collected | 15,077 |
| ✅ Usable review texts | 14,975 |
| 🏪 Unique businesses in nearest-station analysis | 3,133 |
| 📍 Final matched hospitality businesses | 3,056 |

**🌍 Geographical scope:** Republic of Ireland and Northern Ireland.

The analysis brings together public EV charging location information, hospitality business metadata and customer reviews collected through the Google Places API.

## ⚙️ Methodology

The project follows a data analytics workflow combining data collection, processing, geospatial analysis and NLP.

### 1. 📥 Data Collection

- Collected EV charging station location data.
- Retrieved nearby hospitality business information using Google Places API.
- Collected customer reviews associated with the identified businesses.

### 2. 🧹 Data Cleaning and Preparation

- Cleaned and standardised the collected datasets.
- Processed geographical coordinates and business information.
- Prepared customer review text for sentiment analysis.
- Connected the charging station, business and review datasets for analysis.

### 3. 🗺️ Geospatial Analysis

- Used geographical coordinates to identify nearby hospitality businesses.
- Applied the **Haversine formula** to calculate straight-line distances between charging stations and businesses.
- Examined business accessibility across different distance bands.
- Created geographical visualisations to explore the distribution of EV charging stations and nearby hospitality locations.

### 4. 🧠 Sentiment Analysis Using NLP

- Applied **VADER sentiment analysis** to customer reviews.
- Classified reviews into positive, negative and neutral categories.
- Conducted aspect-based sentiment analysis across different elements of the customer experience, including food, staff/service, cleanliness, waiting time, restroom facilities, parking/accessibility and EV charging.
- Manually validated a sample of 100 reviews to assess sentiment classification performance.

### 5. 💼 Business Insights

Combined geographical accessibility and customer sentiment findings to explore how EV travellers could make more informed decisions about hospitality options during charging breaks.

## 🔍 Key Findings

### 📍 1. Geographical Accessibility

- The average distance between a charging station and a nearby business was approximately **148.44 metres**.
- **29.33%** of businesses were located within 100 metres of a charging station.
- **70.35%** were located between 100 and 250 metres.
- Only **0.32%** were located between 250 and 500 metres.

### 😊 2. Overall Customer Sentiment

Out of 14,975 usable customer reviews:

| Sentiment | Reviews | Percentage |
|---|---:|---:|
| 🟢 Positive | 12,490 | 83.41% |
| 🔴 Negative | 2,197 | 14.67% |
| ⚪ Neutral | 288 | 1.92% |

### 🍽️ 3. Aspect-Based Sentiment Analysis

The analysis revealed that customer satisfaction varied across different aspects of the hospitality experience.

| Customer experience aspect | Positive sentiment |
|---|---:|
| 👥 Staff / Service | 78.23% |
| 🧼 Cleanliness | 74.88% |
| 🍴 Food | 67.86% |
| 🚻 Restroom | 54.41% |
| 🅿️ Parking / Accessibility | 48.34% |
| ⏳ Waiting Time | 43.00% |
| ⚡ EV Charging | 36.17% |

💡 **Key Insight:** Although overall customer sentiment was predominantly positive, waiting times and parking/accessibility showed clear opportunities for improvement.

*Note: EV charging sentiment was based on only 47 mentions, so it should be interpreted cautiously.*

### 📈 4. Sentiment Model Validation

VADER was manually evaluated against a sample of 100 customer reviews.

| Evaluation metric | Result |
|---|---:|
| 🎯 Accuracy | 82% |
| ⚖️ Weighted F1-score | 0.79 |
| 📊 Macro F1-score | 0.59 |

The model performed better overall for positive reviews, while neutral sentiment classification remained a challenge.

## 💼 Business Value

The project provides potential value to three key stakeholder groups:

### 🚗 1. EV Travellers

- Discover hospitality businesses near charging stations.
- Consider customer experience insights alongside geographical distance.
- Make more informed decisions about where to spend charging breaks.

### ⚡ 2. EV Companies and Charging Network Operators

- Understand the hospitality ecosystem surrounding charging stations.
- Identify potential opportunities for partnerships with nearby businesses.
- Explore ways to improve the overall charging-stop experience.

### 🏪 3. Hospitality Businesses

- Understand customer sentiment across different service aspects.
- Identify strengths and areas requiring improvement.
- Gain insights that could help improve customer experience and attract more visitors.

## 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| 🐍 Programming | Python |
| 📊 Data Analysis | Pandas, NumPy |
| 🗺️ Geospatial Analysis | Haversine Formula, Folium |
| 🌐 Data Collection | Google Places API |
| 🧠 Natural Language Processing | VADER Sentiment Analysis |
| 📈 Data Visualisation | Seaborn, Matplotlib, Folium |
| 💻 Development Environment | Jupyter Notebook |

*The final repository should reflect the libraries and tools actually used in the submitted notebooks.*

## ⚠️ Limitations

- 📏 Distance calculations represent straight-line geographical distance, not actual walking or driving routes.
- 💬 Online customer reviews may contain selection bias and may not represent every customer's experience.
- 🧠 Sentiment analysis may struggle with sarcasm, context and ambiguous language.
- ⚪ Neutral sentiment classification was less reliable than positive sentiment classification.
- ⚡ Only 47 reviews specifically mentioned EV charging, limiting the conclusions that can be drawn about this aspect.
- 🔍 The analysis identifies patterns and associations; it does not establish a causal relationship between EV charging accessibility and customer sentiment.

## 🚀 Future Scope

Potential future developments include:

- 🛣️ Integrating actual walking and driving distances.
- 🌍 Expanding the analysis to additional geographical regions.
- 🤖 Using advanced transformer-based NLP models to improve sentiment classification.
- ⚡ Collecting more EV charging-specific customer feedback.
- 📱 Developing an interactive web or mobile platform that combines charging station locations, nearby hospitality businesses and customer experience insights.
- 🤝 Exploring partnerships between charging network operators and hospitality businesses.

## 📂 Project Deliverables

The repository is intended to include:

- 📓 Data collection and processing notebooks.
- 🗺️ Geospatial analysis.
- 🧠 NLP and sentiment analysis.
- 📊 Data visualisations and geographical maps.
- 🎤 Final project presentation.
- 📖 Documentation and instructions for reproducing the analysis.

## 🏁 Conclusion

This project demonstrates how geospatial analytics and NLP can be combined to explore the relationship between EV charging accessibility and customer experience at nearby hospitality businesses.

Rather than focusing solely on finding the nearest business, the analysis introduces an additional layer of customer sentiment insights, potentially helping EV travellers make better-informed charging-stop decisions while providing useful information to hospitality businesses and charging network operators.

---

### 🏷️ Project Information

- **Project Area:** Data Analytics | Geospatial Analytics | Natural Language Processing | Customer Experience
- **Geographical Focus:** Republic of Ireland and Northern Ireland
- **Project Type:** MSc Data Analytics – Domain Applications
