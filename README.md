# Yelp Sentiment Analysis Project

## Overview

This project implements a sentiment analysis model for Yelp reviews using DistilBERT, a lightweight transformer model. The model classifies reviews into 5 sentiment categories (corresponding to 1-5 star ratings) using natural language processing techniques.

## Project Structure

```
.
├── README.md
├── Screenshots/
│   ├── NVIDIA_Tesla_V100_Hardware_Authentication.png
│   ├── Yelp_Model_Performance_Metrics_PaulMickyDCosta.png
│   └── Yelp_Sentiment_Analysis_Project_PaulMickyDCosta.png
├── document/
│   ├── Yelp_Full_Model_Performance_Report_PaulMickyDCosta.pdf
│   └── Yelp_Project_Technical_Justification_Paul_Costa.pdf
├── video/ (not included in GitHub - see YouTube link in Documentation section)
│   └── Yelp_Sentiment_Analysis_Video_PaulMickyDCosta.mp4
└── yelp_model_final/
    ├── config.json
    ├── model.safetensors
    ├── tokenizer_config.json
    ├── tokenizer.json
    └── training_args.bin
```

## Model Architecture

- **Base Model**: DistilBERT (DistilBertForSequenceClassification)
- **Task**: Single-label classification
- **Number of Classes**: 5 (LABEL_0 through LABEL_4)
- **Max Sequence Length**: 512 tokens
- **Hidden Dimension**: 768
- **Number of Layers**: 6
- **Number of Attention Heads**: 12

## Screenshots

### Project Overview
![Yelp Sentiment Analysis Project](Screenshots/Yelp_Sentiment_Analysis_Project_PaulMickyDCosta.png)

### Model Performance Metrics
![Model Performance Metrics](Screenshots/Yelp_Model_Performance_Metrics_PaulMickyDCosta.png)

### Model Training
![Model Training on NVIDIA Tesla V100](Screenshots/NVIDIA_Tesla_V100_Hardware_Authentication.png)

## Documentation

- **Full Performance Report**: See `document/Yelp_Full_Model_Performance_Report_PaulMickyDCosta.pdf`
- **Technical Justification**: See `document/Yelp_Project_Technical_Justification_Paul_Costa.pdf`
- **Video Demonstration**: [Watch on YouTube](https://www.youtube.com/watch?v=O_Yit2mdhwA)
  - *Note: If this project is uploaded to GitHub, the video folder will not be available. Please use the YouTube link above to watch the demonstration.*

## Model Details

The trained model is stored in the `yelp_model_final/` directory and includes:
- Model weights (`model.safetensors`)
- Tokenizer configuration and vocabulary
- Training arguments
- Model configuration

## Authors

- Paul Micky D Costa

## License

This project is part of a Natural Language Processing final project.

