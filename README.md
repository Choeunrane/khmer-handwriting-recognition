# khmer-handwriting-recognition
Khmer handwritten text recognition with ResNet + Transformer + CTC
# Khmer Handwritten Text Recognition

Line-level Khmer handwriting recognition: the input is an image of one handwritten
text line, and the output is the recognised text.
Models: ResNet + Transformer + CTC (baseline, augmented, pretrained) compared with
the zero-shot Netra-OCR.

## Results (official test set, 217 lines)
| Model | CER | WER |
|---|---|---|
| Netra-OCR (zero-shot) | 50.92% | 155.88% |
| ResNet + Transformer + CTC (baseline) | 27.74% | 92.29% |
| + Pretraining + fine-tuning | 22.87% | 88.25% |
| **+ Augmentation (best)** | 19.57% | 82.85% |

## Trained model
Weights and vocabulary: https://huggingface.co/RaneChoeun/khmer-htr-resnet-transformer-ctc

## Dataset
Khmer handwritten OCR dataset (`khmer_hw_ocr_v1.0_gold`, 1,606 train / 194 val / 217 test lines).
The dataset is not stored in this repository. Add it to Kaggle as an input, or download
it and set `DATA_DIR` in the notebooks.

## How to train
1. Open `models/augmented/02_resnet_transformer_augmented.ipynb` in Kaggle (GPU on).
2. Add the Khmer OCR dataset as input and check `DATA_DIR` in the first cell.
3. Run all cells. The best checkpoint is saved as `best_resnet_transformer_ctc_aug.pth`.

## How to evaluate
The last cells of the notebook load the best checkpoint and evaluate on the test set,
printing CER and WER and saving `test_predictions.csv`. To evaluate without training,
download the weights from Hugging Face and load them as shown in the model card.

## Test predictions
`results/test_predictions.csv` has two columns: `line_id`, `predicted_text`.

## Demo
Coming soon (`demo/app.py`).

## Team
Im Sreypin
Ouk Vatana
Kim solida
Chhorn Sothea
Choeun Rane
