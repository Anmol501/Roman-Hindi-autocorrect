# Roman-to-Hindi Autocorrect using WX Phonetic Mapping

This project autocorrects noisy Romanized Hindi inputs and returns correct Devanagari outputs using:

- Phonetic sliding-window substitution (custom WX mapping)
- Levenshtein Distance (edit distance)
- Frequency ranking from real Hindi corpus
- Output in Hindi script using WX → Devanagari conversion

## Example

Input: `prakriti`  
Corrected WX: `prakqti`  
Top Suggestions:  
- `prakqwi` → प्रकृति  
- `prakata` → प्रकट

## Files

- `main.ipynb`: Full notebook
- `all_words.txt`: Hindi word corpus in WX
- `FreqDist_Merged.txt`: Frequency dictionary
- `mapping.py` (optional): Your phonetic dictionary

## Dependencies

Use in Google Colab. Just install:
```bash
pip install indic-transliteration
