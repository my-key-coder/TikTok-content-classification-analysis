# TikTok Video Classification Project

## Overview

This project analyzes TikTok video data to understand how videos labeled as "claims" and "opinions" differ in terms of engagement and author behavior. Using basic machine learning models, the goal is to classify videos into claims or opinions and explore which features are most informative for this task.

**Project Focus:**
- Data exploration and understanding
- Feature engineering basics
- Model interpretation
- Business relevance
- Learning-oriented approach (not production deployment)

## Dataset

The dataset (`tiktok_dataset.csv`) contains 19,382 TikTok videos with the following features:

- `claim_status` – Target variable (claim/opinion)
- `video_id` – Unique video identifier
- `video_duration_sec` – Video duration in seconds
- `video_transcription_text` – Transcribed text from the video
- `verified_status` – Whether the author is verified
- `author_ban_status` – Author status (active/under review/banned)
- `video_view_count` – Number of views
- `video_like_count` – Number of likes
- `video_share_count` – Number of shares
- `video_download_count` – Number of downloads
- `video_comment_count` – Number of comments

The dataset is relatively clean and balanced, making it suitable for exploratory analysis and introductory classification modeling.

## Key Findings

### Class Distribution
- **Claims**: ~50%
- **Opinions**: ~50%
- This balance helps reduce bias during model training and evaluation.

### Engagement Patterns
Videos labeled as claims tend to receive:
- More views
- Higher like, share, and comment counts
- This suggests claim-based content often drives stronger audience reactions.

### Author Behavior
- Videos from banned or under-review authors show noticeably higher engagement
- This may indicate controversial content attracts more interaction
- Engagement alone does not necessarily indicate content quality

### Video Characteristics
- **Duration**: All videos fall within 50–60 seconds (not a distinguishing factor)
- **View Distribution**: Highly skewed - most videos have low views, few have extremely high engagement

## Feature Engineering

To better compare engagement across videos, simple rate-based features were created:
- Likes per view
- Shares per view
- Comments per view

These features help normalize engagement and make comparisons more meaningful than raw counts.

## Modeling Approach

Two basic classification models were explored:

### Random Forest & XGBoost
**Why these models?**
- Handle non-linear relationships well
- Work effectively with mixed feature types
- Provide feature importance for interpretation
- Focus on understanding model behavior, not optimization

## Model Performance

The Random Forest model performed very well on the test dataset, achieving high precision and recall for both classes.

### Important Context
The strong performance is likely influenced by:
- Dataset structure
- Presence of engagement-based features closely related to target labels
- This project treats the model as a learning exercise and proof of concept

**Real-world note**: Performance would likely be lower due to evolving user behavior and delayed engagement signals.

## Feature Importance

Most influential features for classification:
1. Likes per view
2. Shares per view
3. Comment count
4. View count

This confirms that user interaction patterns play a major role in distinguishing claims from opinions.

## Real-World Relevance

This project reflects real challenges faced by social media platforms:

### Content Moderation Support
- Helps prioritize videos that make claims for further review
- Reduces manual effort by automating initial classification
- Enables faster response to potentially misleading content

### Business Value
- Improves moderation efficiency
- Supports safer content ecosystems
- Assists in resource allocation for human reviewers

## Project Structure

```
TikTok_video_classification_project/
├── README.md
├── tiktok_dataset.csv
└── TikTok_video_classification_project.ipynb
```

## Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- scikit-learn
- xgboost

## Limitations

**Intentional limitations** (appropriate for beginner-level project):
- Engagement metrics are post-publication signals, not available at upload time
- No analysis of video text or visuals
- Results based on static dataset, may not fully generalize to real-world data

## Future Improvements

- Add basic NLP analysis using video transcription text
- Compare engagement-based models with text-only models
- Test model performance without engagement features
- Explore time-based patterns (early vs. late engagement)

## Conclusion

This project demonstrates how data analysis and basic machine learning can be applied to understand content behavior on social media platforms.

**Learning Outcomes:**
- Exploring data thoughtfully
- Asking the right questions
- Interpreting results in a business context
- Building a foundation for further learning in data analysis and applied machine learning