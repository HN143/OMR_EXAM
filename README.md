## OMR_EXAM

This project supports **multiple-choice answer sheet recognition (OMR)** via the following pipeline:

- **Detect** the positions of answer bubbles using **YOLOv8-detect**
- **Data augmentation** using **DCGAN** to generate synthetic ROI/OMR images
- **Align** (transform) student images to the template using **ORB + Homography**
- **Classify** the state of each bubble (e.g. `confirmed`/`crossedout`/`empty`) using **EfficientNet-B0** or **YOLOv8-cls**
- **Grade / export reports** to `.csv`

> Note: most notebooks are written for the Colab environment (`/content/...`, cells like `!pip install`, `!unzip`). When running locally on Windows, you need to update paths and the unpacking steps.

---

## Project Structure & Description of Each File

### Product pipeline (grading)

- `OMR_product/OMR_exam.ipynb`  
  OMR grading pipeline driven by `USER_INPUT_METADATA`:
  - Load weights: `best_yolo26.pt` (detect), `efficientnet-b0-gan.pth` (classify)
  - Create ROI layout from **template images** using YOLO-detect + box filtering
  - Align student images to the template using `align_images()` (ORB/Homography)
  - Crop ROIs by layout → batch inference using `OMR_Classifier.predict_batch()`
  - Grade using `grade_sheet_dynamic()` → export `ket_qua_cham_thi_hoan_thien.csv`

### Evaluation pipeline (evaluation using `.mat` metadata)

- `eval_pipeline/OMR_eval_pipeline.ipynb`  
  Evaluation pipeline measuring accuracy against ground-truth in `.mat` files:
  - Read question structure & answers from `modelAnswerMetadata.mat`
  - Read the list of sheets and GT labels from `exams.mat`
  - Create template layouts for **multiple exams / multiple pages** (cached by `(exam_id, page_num)`)
  - Align + crop ROI + classify (choose `MODEL_TYPE='yolo'` or `'efficientnet'`)
  - Compare AI vs GT per question (`evaluate_recognition_performance`)  
  - Export:
    - `omr_recognition_evaluation.csv` (detailed)
    - `omr_recognition_summary.csv` (summary — if the notebook writes this file)

- `eval_toa_do_chuan/OMR_eval_toa_do_chuan.ipynb`  
  Evaluation notebook for the **grading/scoring pipeline using pre-defined (ground-truth) bubble coordinates** (instead of auto-detecting coordinates). This is used to measure the system’s scoring performance when the coordinate layout is already available.

### Data augmentation / dataset definition

- `data_augmention/crossedout_augment.ipynb`  
  Augment the `crossedout` class, expanding the original dataset from **202** to **3890** samples.

- `data_augmention/data_split.ipynb`  
  Split the classification dataset into **70% train / 20% val / 10% test**.

- `data_augmention/add_data_gan.ipynb`  
  Add **1000 GAN-generated** images of the `crossedout` class into the `crossedout` class of the **training split**.

### GAN training (generating synthetic data)

- `GAN/train_DCGAN.ipynb`  
  Train **DCGAN** to generate images (often used for the `crossedout` class in this repo).  
  The notebook includes:
  - A dataset loader based on `torchvision.datasets.ImageFolder`
  - `Generator/Discriminator` following the DCGAN architecture
  - Saving checkpoints + generated images and a results zip

Important note inside the notebook: the `unzip` step and `DATA_PATH` may be **inconsistent** (e.g. unzip into `/content/class_crossout/` but training loads `/content/gan_data`). When running, update them to be consistent.

### Training detect / classify models

- `train_yolo26_detect/train_yolo26s.ipynb`  
  Notebook to train YOLOv8-detect for bubbles. Usually uses YOLO-format datasets (images + `.txt` labels) and a YAML config.

- `data/train-detect/omr_bubbles/data.yaml`  
  YOLO-detect dataset configuration (paths for `train/val`, number of classes `nc=1`, class name `bubble`).

- `train_cls/efficientnet_b0/train_efficientNet_b0.ipynb`  
  Fine-tune EfficientNet-B0 for bubble ROIs ((with/without GAN synthetic data).

- `train_cls/resnet50/train_resnet50_omr.ipynb`, 
  Fine-tune ResNet50 for bubble ROIs (with/without GAN synthetic data).

- `train_cls/yolo26_cls/finetune_yolo26_cls.ipynb`  
  Fine-tune YOLOv8-cls for bubble ROIs (with/without GAN synthetic data).

- `train_cls/eval_all_model.ipynb`  
  Notebooks to compare/evaluate multiple classifier models.

---

## Environment Requirements (Suggested for Local Windows)

Since the repo includes `requirements.txt`, you can install the dependencies used in the notebooks:

- `numpy`, `pandas`
- `opencv-python`
- `torch`, `torchvision` (choose the appropriate CUDA/CPU build)
- `ultralytics`
- `scipy` (reading `.mat` files in the evaluation pipeline)
- `matplotlib`, `seaborn` (for plotting charts)
- `jupyter` or `jupyterlab`

Create a virtual environment and install packages (PowerShell):

```bash
python -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
pip install numpy pandas opencv-python ultralytics scipy matplotlib seaborn jupyter
```

> If you run PyTorch with GPU, install `torch/torchvision` according to the official CUDA instructions for your machine.

---

## How to Run Each Part

### 1) Run the Grading Pipeline (product notebook)

File: `OMR_product/OMR_exam.ipynb`

1. Open the notebook with Jupyter:

```bash
jupyter lab
```

2. In the notebook, update configuration variables for your machine:
   - `YOLO_DETECT_PATH`: path to detect weights (`.pt`)
   - `EFFICIENTNET_WEIGHTS_PATH`: path to classifier weights (`.pth`)
   - `IMAGE_FOLDER_PATH`: folder containing student exam images (e.g. `exam/exam5/`)
   - `USER_INPUT_METADATA`: template image paths + question structure + answers
   - Student image naming convention parsed by the notebook: `SBD_examId_page.jpg` (e.g. `10299_exam5_1.jpg`)

3. Run all cells. The output is typically `ket_qua_cham_thi_hoan_thien.csv` (or `OUTPUT_FILE` if you set it).

### 2) Run the Evaluation Pipeline (ground-truth from `.mat`)

File: `eval_pipeline/OMR_eval_pipeline.ipynb`

1. Update data/weights paths:
   - `MODEL_METADATA_FILE` (vd `modelAnswerMetadata.mat`)
   - `EXAMS_METADATA_FILE` (vd `exams.mat`)
   - `YOLO_DETECT_PATH`, `YOLO_CLASSIFY_PATH` or `EFFICIENTNET_PATH`
   - `IMAGE_FOLDER_PATH`, `TEMPLATE_PATH` (e.g. `IMAGE_FOLDER_PATH="AnswerSheet"`, `TEMPLATE_PATH="ModelAnswer"`)
2. Choose `MODEL_TYPE = 'yolo'` or `MODEL_TYPE = 'efficientnet'`
3. Run all cells. Output is usually `omr_recognition_evaluation.csv` (detailed) and a summary printed to the console.

### 3) Run the Scoring Evaluation with Pre-defined Coordinates

File: `eval_toa_do_chuan/OMR_eval_toa_do_chuan.ipynb`

- This notebook evaluates the **end-to-end scoring/grading performance** when bubble coordinates are already available (pre-defined/ground-truth), instead of relying on coordinate auto-detection.
- Update the same key paths as needed (e.g. student sheets folder and template folder), then run all cells to generate the evaluation report(s).

### 4) Train YOLO26 (bubble detector)

File: `train_yolo26_detect/train_yolo26s.ipynb`

- Make sure the dataset follows the YOLO format and the config in `data/dataset-detect/omr_bubbles/data.yaml` points to the correct `train/val` folders.
- Run the notebook following its instructions (often: install `ultralytics` → run `yolo detect train ...`).

### 5) Train Classifiers (EfficientNet/ResNet/YOLO-cls)

Files in `train_cls/**.ipynb`

- Prepare the ROI dataset in the structure required by the notebook (often `ImageFolder`-style folders per class).
- Datasets used in this project:
  - **Baseline scenario**: `data_split` (train/val/test split)
  - **GAN-augmented scenario**: `data_split_gan` (train set includes additional GAN `crossedout` images)
- Run the notebook for the model you want.
- The output is typically:
  - `.pth` weights for EfficientNet/ResNet
  - `.pt` weights for YOLO-cls

### 6) Train DCGAN (generate synthetic data)

File: `GAN/train_DCGAN.ipynb`

- Use the **augmented `crossedout` class dataset** (after running `data_augmention/crossedout_augment.ipynb`) as the training data for DCGAN.
- Prepare the dataset in `ImageFolder` structure (each class is a subfolder).
- Set `DATA_PATH` correctly.
- Run the notebook to train and generate images. Since it uses Colab-style `zip/unzip` cells, on local Windows you need to change the unpacking/packing approach.

---
---

## Project Cleanup Suggestions (Recommended)

- The `myenv/` folder is a (very large) virtual environment — **do not** commit/share it.
- Keep `requirements.txt` to reproduce the environment more easily (if you want, I can help regenerate it from the current imports).

## Link data
- https://drive.google.com/drive/folders/1pyeTVVInFBqBJGe_LFwhmLm8iNxZRV-4?usp=drive_link

