# CodeAlpha_Data-Analytics2
# TASK 3: Data Visualization
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import os

def create_visualizations():
    print("--- Starting Task 3: Data Visualization ---")
    
    if not os.path.exists("amazon_reviews.csv"):
        print("Error: 'amazon_reviews.csv' not found. Please run task2_eda.py first!")
        return
        
    df = pd.read_csv("amazon_reviews.csv")
    
    # Set standard theme style
    sns.set_theme(style="whitegrid")
    fig, axes = plt.subplots(1, 2, figsize=(14, 6))
    
    # Plot 1: Rating Distribution (Bar Plot)
    sns.countplot(data=df, x='Rating', ax=axes[0], palette="viridis")
    axes[0].set_title('Distribution of Customer Ratings', fontsize=14, fontweight='bold')
    axes[0].set_xlabel('Rating Star')
    axes[0].set_ylabel('Number of Reviews')
    
    # Plot 2: Product Category breakdown (Pie Chart)
    category_counts = df['Product_Category'].value_counts()
    axes[1].pie(category_counts, labels=category_counts.index, autopct='%1.1f%%', colors=['#ff9999','#66b3ff','#99ff99'])
    axes[1].set_title('Reviews Breakdown by Product Category', fontsize=14, fontweight='bold')
    
    plt.tight_layout()
    output_image = "review_visualizations.png"
    plt.savefig(output_image, dpi=150)
    plt.close()
    
    print(f"Task 3 Complete! Visualizations successfully saved as '{output_image}'")

if _name_ == "_main_":
    create_visualizations()
