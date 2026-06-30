# Social Media Engagement Prediction

Analyzed 5,000 social media posts across six platforms to identify what drives engagement rate, using statistical testing and regression modeling.

**Dataset:** [Social Media Engagement Dataset](https://www.kaggle.com/datasets/aviral342/social-media-engagement-dataset) (Kaggle, synthetic)

## Key Findings
- Follower count is the strongest (inverse) driver of engagement rate: Nano accounts average far higher engagement than Macro accounts (correlation: -0.21). Nano's average is skewed by outliers and small sample size (97 posts); median (90%) is more reliable than mean (242%).
- Platform significantly affects engagement (ANOVA p < 0.001) — TikTok averages 41.8% vs LinkedIn's 1.75%, a 24x gap.
- Random Forest regression explains ~48% of variance in engagement rate (R²=0.475, RMSE=88.85) using account, content, and platform features.
- Feature importance confirms the story: Follower_Count (55%) and Likes (33%) account for ~88% of predictive power — far outweighing platform or content type alone.

## Limitations
Dataset is synthetically generated for educational/research purposes, not real platform data. Findings reflect engineered patterns, not live campaign results.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn, scipy