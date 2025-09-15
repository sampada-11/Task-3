# 🥣 Cereal Nutrition Dataset Visualization

## 📌 Project Overview
This project explores the **Cereal Nutrition Dataset**, which contains detailed nutritional information for various breakfast cereals.  
The dataset includes attributes such as calories, protein, fat, sodium, fiber, carbohydrates, sugars, potassium, vitamins, shelf placement, weight, serving size, and consumer rating.  

The goal of this analysis is to visualize patterns in cereal nutrition and extract insights into **manufacturers, nutrition distribution, and consumer preferences**.  

---

## 📂 Project Structure
sam_task3/
│── cereal.csv # Dataset
│── task3.ipynb # Jupyter Notebook with analysis
│── README.md # Documentation with insights
│── bar-plot.png # Bar Plot – Manufacturer Count
│── box_plot.png # Box Plot – Protein by Manufacturer
│── KDE-PLOT.png # KDE Plot – Calories Distribution
│── voilin-plot.png # Violin Plot – Sugar by Type
│── swarm-plot.png # Swarm Plot – Rating vs Calories



---

## 📊 Visualizations & Insights

### 1️⃣ Bar Plot – Number of Cereals per Manufacturer
![Bar Plot](bar-plot.png) 
Insights:  
- Manufacturer **K** has the highest number of cereals, followed by **G**.  
- Smaller manufacturers like **A** contribute very few products.  
- A few big companies dominate the cereal market.  

---

### 2️⃣ Box Plot – Protein Content by Manufacturer
![Box Plot](box_plot.png) 
Insights:  
- Most cereals contain **2–4 grams of protein**.  
- Manufacturer **Q** has a wider spread, indicating more variation in protein levels.  
- Some cereals are unusually high in protein (outliers).  

---

### 3️⃣ KDE Plot – Calories in Cereals
![KDE Plot](KDE-PLOT.png) 
Insights:   
- Most cereals cluster around **100–120 calories** per serving.  
- Few cereals exceed **150 calories**.  
- Distribution is slightly right-skewed (a few higher-calorie cereals).  

---

### 4️⃣ Violin Plot – Sugar Content by Cereal Type
![Violin Plot](voilin-plot.png) 
Insights:   
- **Cold cereals (C)** have much higher sugar variation than **Hot cereals (H)**.  
- Cold cereals range from **0 g to 15 g** sugar, while hot cereals stay mostly under **5 g**.  
- Cold cereals are **more sugar-heavy**, aligning with consumer preference for sweetness.  

---

### 5️⃣ Swarm Plot – Rating vs Calories (by Cereal Type)
![Swarm Plot](swarm-plot.png)  
Insights:  
- Cereals with **70–120 calories** tend to get higher ratings.  
- Very low-calorie and very high-calorie cereals receive **lower ratings**.  
- Cold cereals dominate higher rating ranges, while hot cereals are fewer.  

---

## ✅ Conclusion
This visualization project highlights key consumer trends:  
- **Major manufacturers dominate** the market.  
- Consumers prefer **moderate-calorie cereals** with balanced nutrition.  
- **Cold cereals are more popular** but also tend to be higher in sugar.  
- **Protein and calorie levels** play an important role in cereal ratings.  

This analysis can help **manufacturers and nutritionists** understand consumer preferences and design better cereal products.  

---