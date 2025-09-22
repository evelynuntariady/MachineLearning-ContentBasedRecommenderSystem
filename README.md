# MachineLearning-ContentBasedRecommenderSystem

This project develops a content-based recommendation system that suggests restaurants to users based on their preferences and restaurant attributes. The system combines multiple restaurant features into a text representation and applies similarity measures to generate recommendations.

Features :
1. Data Preparation
   
   Combined categorical features (cuisines, rest_type, listed_in(type), online_order, book_table) into a single text column
   
   Mapped boolean features (sell_beverages, sell_chinese_food, sell_desserts) into descriptive token
   
   Preprocessed text by handling missing values
   
2. Feature Engineering
   
   Created a text-based representation for each restaurant
   
3. Applied vectorization techniques (TF-IDF)
