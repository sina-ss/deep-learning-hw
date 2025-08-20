# Deep Learning Assignment 2 - Image Captioning

**Course:** Deep Learning (Second Semester 1403-1404)  
**Topic:** Image Captioning using Recurrent and Convolutional Neural Networks

## Assignment 2: Image Captioning System

**Objective:** Create an image captioning system using Recurrent and Convolutional Neural Networks.

### Part A: Data Collection

- **Dataset:** Use Flickr8k dataset
- **Download Options:**
  - Direct download from provided link
  - Use Kaggle notebook directly
- **Dataset Details:**
  - 8,000 images
  - Each image has 5 captions
- **Tasks:**
  1. Obtain general intuition about the data
  2. Store data based on image ID and Caption in dictionary or suitable data structure

### Part B: Caption Data Cleaning

**Preprocessing Requirements:**

1. Convert all words in captions to lowercase
2. Remove punctuation and words containing numbers
3. Avoid single-character words
4. Use `string` library for implementation
5. **Storage:** Save cleaned captions to hard disk file and load when needed to avoid cache memory occupation

_Note: Additional useful preprocessing will earn bonus points_

### Part C: Vocabulary Creation

**Requirements:**

1. Create vocabulary from unique words in all captions
2. Extract all unique words from captions
3. Remove words that appear less than 10 times
4. Display total word count

### Part D: Training Data Preparation

**Tasks:**

1. Use `Flickr_8k_trainImages.txt` file containing training image names
2. 6,000 images available for training data
3. Retrieve captions from saved file
4. Add `<START>` and `<END>` tokens to beginning and end of each caption
5. These tokens are essential for marking sentence boundaries

### Part E: Image Feature Extraction (Transfer Learning)

**Requirements:**

1. Need vector representation of images
2. Use pre-trained network trained on ImageNet dataset
3. **Goal:** Not classification, but fixed-length vector representation
4. Implement `encode()` function to convert training images to d-dimensional representation
5. Similarly convert test images to d-dimensions and save to disk

### Part F: Text Tokenization

**Objectives:**

1. Predict captions word-by-word
2. Convert words to fixed vector representation
3. Create two dictionaries: `word2idx` and `idx2word`
4. Represent vocabulary words with integer numbers
5. Find maximum length of captions (important for padding)

_Note: Pre-made tokenizers exist for different languages, but implement this section yourself_

### Part G: Data Generator Implementation

**Requirements:**

1. Use data generator to prepare data
2. Feed data to network in mini-batches
3. Pad all captions to maximum length using `<PAD>` token
4. **Recommended Method:** Use `pad_sequence`
5. **Data Generator Specifications:**
   - Acts like iterator
   - Each step has 2 inputs and 1 output
   - **Output:** Next word (LSTM target)
   - **Inputs:** Image and all words before target word

### Part H: Word Embeddings

**Implementation:**

1. Convert all words to vector representation
2. Use pre-trained GLOVE embeddings (strong representation)
3. Alternative embeddings can be used
4. Implement `embedding_matrix` for all unique words
5. **Important:** Freeze embedding layer after using pre-trained representation

_Note: GLOVE usage recommended for accuracy, but can be learned during training process_

### Part I: Architecture Design

**System Components:**

1. **Encoding:** Convert images to features
2. **Decoding:** Process embedded words with image features from previous stage
3. **Implementation:** Design architecture according to your preferences

### Part J: Model Evaluation

**Testing Requirements:**

1. Apply trained model to test images
2. Include generated captions in report
3. **Stop Condition:** Stop caption generation when `<END>` token is generated

---

## Technical Notes

### Footnotes

1. **Recurrent** - Recurrent Neural Networks
2. **Convolutional** - Convolutional Neural Networks
3. **Image Captioning** - شرحگذاری تصویر
4. **Pre-processing** - پیش‌پردازش
5. **Pre-trained Network** - شبکه پیش‌آموزش‌یافته
6. **Classification** - دسته‌بندی

### Key Libraries Expected

- TensorFlow/Keras
- NumPy
- Pandas
- PIL/OpenCV for image processing
- NLTK/string for text processing
- Matplotlib for visualization

### Evaluation Criteria

- Code functionality and execution
- Analysis and understanding of results
- Report quality and completeness
- Proper use of Git version control
- Innovation in approach and preprocessing techniques
