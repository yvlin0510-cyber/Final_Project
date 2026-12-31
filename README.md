# Final_Project

# Population Aging and Dementia Care Burden in Taiwan
### 台灣各縣市人口高齡化與失智症照護負擔

## About Me
I am a freshman learning how Python can be used to explore a simple public dataset and tell a data-driven story.

## My Question
* **中文**：各縣市的高齡人口比例，是否與失智症通報人數（照護負擔）成正比？
* **English**: Is the proportion of the elderly population (aged 65+) in each county positively related to the number of reported dementia cases (care burden)?

## My Dataset
This practice dataset is compiled from Taiwan's public government statistics (Ministry of the Interior & Ministry of Health and Welfare). It contains 22 counties/cities with the following key fields:
- `county_en`: County or City name in English
- `elderly_pct`: Percentage of elderly population aged 65+ (%)
- `cases`: Number of reported dementia cases (persons)

## Python Tools
- Python 3
- pandas
- matplotlib
- numpy

## Results

### Figure 1. Elderly Population Ratio by County in Taiwan (2023)
![Bar chart](images/figure1.png)

The average proportion of the elderly population across Taiwan's 22 counties is **18.3%**. **Chiayi County (22.2%)** and **Taipei City (21.7%)** rank as the top two most aged regions. Overall, 6 counties have entered a super-aged state with an elderly ratio exceeding 20%, whereas **Hsinchu County (13.9%)** and **Hsinchu City (14.2%)** remain the youngest regions.

### Figure 2. Dementia Care Burden vs. Population Aging in Taiwan
![Scatter plot](images/figure2.png)

The scatter plot shows a clear positive trend between the elderly population ratio and the number of reported dementia cases across counties, indicating that regions with higher aging levels face greater demand for dementia care resources.

## Code I Can Explain

### 1. Calculate a mean value
avg_elderly = df['elderly_pct'].mean()
This selects the `elderly_pct` column from the pandas DataFrame and calculates the arithmetic mean across all 22 counties in Taiwan.

### 2. Draw a horizontal bar chart with a benchmark line
plt.barh(df_sorted['county_en'], df_sorted['elderly_pct'], color='#0072b2')
plt.axvline(x=avg_elderly, color='#d55e00', linestyle='--', label='Taiwan Average')
This uses matplotlib to create a horizontal bar chart sorted by aging ratio, and adds a vertical dashed red line representing the nationwide average ratio for easy comparison.

### 3. Create a scatter plot with a trendline
plt.scatter(df['elderly_pct'], df['cases'])
z = np.polyfit(df['elderly_pct'], df['cases'], 1)
p = np.poly1d(z)
plt.plot(x_trend, p(x_trend), linestyle='--')
This plots the elderly ratio on the X-axis and reported dementia cases on the Y-axis, then calculates and fits a linear trendline using `numpy.polyfit` to visualize the correlation between the two variables.

## How I Used GenAI
I consulted GenAI to resolve cross-platform Chinese font display issues by converting chart text into clear English labels, and to help structure the Matplotlib code cleanly for GitHub presentation.

## What I Learned
I learned how to construct a pandas DataFrame, calculate summary statistics, create custom figures with Matplotlib, organize a GitHub repository structure, and explain Python data analysis in my own words.

## Notebook
[Open the Jupyter notebook](notebook/project.ipynb)

## My Colab Notebook
The submitted notebook is available here:

[Open My Google Colab Notebook](https://colab.research.google.com/drive/1lI4ksL_4nuX9dBpBIbwrbUQ62VJQ8rNK)

> Make sure the Google Drive sharing setting is **Anyone with the link → Viewer** so the notebook can be opened by your instructor.

## Project Demonstration Video
The submitted repository contains an MP4 laptop screen recording demonstrating the project. In the video, I walk through the GitHub README, run the code in Jupyter Notebook, explain the two figures, and explain 3 key code blocks.

Filename: `video/project_demo.mp4`
```

🎙️ 如果你需要錄製 1~2 分鐘的 **`project_demo.mp4` 螢幕錄影展示影片**，我可以為你擬一份順暢的口頭報告草稿，方便你照著唸或參考口述！
