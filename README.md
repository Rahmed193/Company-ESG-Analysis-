# Company-ESG-Analysis-
Python data analysis with Machine Learning

**Insight 1: ESG Performance varies significantly across industries**

The industry ESG Analysis revealed substantial differences in sustainability performance across sectors. Finance achieved the highest average ESG score (64.86), followed by Technology (63.59) and Healthcare (57.57). In contrast, Transportation (46.38) and Energy (49.36) recorded the lowest average ESG Scores. The overall mean ESG score across all companies was 54.93 (standard deviation = 15.87), indicating considerable variation in ESG performance. These differences suggest that industry-specific regulations, operational practices, and stakeholder expectations significantly influence sustainability outcomes. 


**Insight 2: Revenue Distribution is positively skewed**

The revenue distribution showed a strong positive skew, indicating that while most companies generate relatively moderate revenues, a small number of firms account for exceptionally large revenues. The median revenue was 1,951.8, whereas the mean revenue was subsantially higher at 4,807.35, reflecting the influence of high-revenue outliers. Revenue ranged from 35.9 to 180,810.4, demonstrating the wide variation in company size within the dataset. This pattern suggests that a relatively small group of large corporations dominates overall market revenue. 

**Insight 3: ESG Scores Exhibit Relationships with Financial Performance Indicators**

The correlation analysis explored relationships between ESG performance and key financial metrics, including Revenue, Market Capitalization, and Profit Margin. The dataset showed an average market capitalization of 13,809.57 and an average profit margin of 10.90%. While correlation does not imply causation, the observed relationships suggest that companies with stronger ESG performance may also exhibit stronger financial characteristics. This finding aligns with the growing view that sustainable business practices can support long-term value creation and operational resilience.

**Insight 4: Industry ESG Rankings Highlight Sustainability Leaders**

Industry ranking analysis identified Finance (64.86) and Technology (63.59) as the leading sectors in ESG performance, significantly exceeding the overall average ESG score of 54.93. Healthcare (57.57), Retail (56.03), and Consumer Goods (55.18) also performed above average. Conversely, Transportation (46.38) and Energy (49.36) ranked lowest. These results suggest that sectors with stronger governance structures, regulatory oversight, and sustainability initiatives tend to achieve higher ESG performance, making them potentially attractive for ESG-focused investment strategies.

**Insight 5: ESG Metrics Contribute Meaningfully to Growth Prediction**

The Random Forest model identified Revenue as the most important predictor of company Growth Rate, with a feature importance score of 30.33%. ESG Overall Score was the second most influential variable (24.73%), followed by Market Capitalization (23.64%) and Profit Margin (21.30%). This indicates that ESG performance contributes meaningful predictive information alongside traditional financial metrics. However, the model achieved a relatively low R² score of 0.025 and a Mean Absolute Error (MAE) of 7.22, suggesting that while these variables influence growth, a substantial portion of growth variation is explained by other factors not included in the model. ESG metrics therefore appear to provide additional value but should be considered alongside a broader set of business and market indicators when forecasting future growth.
