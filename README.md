# Recipe Ingredient Entity Extraction with CRF

Tags each token of a recipe's ingredient list as an ingredient, a quantity or a unit, using a Conditional Random Field sequence model.

## Results

- 99.86% token accuracy on validation (4 errors in 2,876 tokens)
- 285 recipes, about 10K tokens, with class weights for the 75% majority class
- Data validation that found and removed 5 misaligned rows before training

## Files

- `Recipe_Ingredient_NER.ipynb`
- `Recipe_Ingredient_NER_Report.pdf`

## Tech stack

Python, sklearn-crfsuite, spaCy, pandas, scikit-learn

## Data

A labelled recipe-ingredient dataset provided with the course. Not included here.

## Context

Coursework for the Executive Diploma in Artificial Intelligence and Machine Learning, IIIT Bangalore (2025–2027), by Adithya B Shetty.
