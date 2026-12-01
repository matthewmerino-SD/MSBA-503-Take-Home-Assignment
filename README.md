# MSBA-503-Take-Home-Assignment

Object Detection Comparison: YOLO vs Faster R-CNN

This project compares two pretrained deep learning object detectors from computer vision, YOLO and Faster R-CNN, for my MSBA 503 take-home assignment. Both models find objects in a photo, draw a box around each one and give a category and a probability. The code builds on the detection demonstrations from class, and all results appear when the notebook (MSBA_object_detection_Merino_.ipynb) is run.

Images

The analysis uses 10 photos collected from online sources. The photos are not stored in this repository. To rerun the study, make a folder named images next to the notebook and add 10 to 15 JPG, PNG or WebP photos of everyday scenes with several recognizable objects, such as streets, offices, kitchens, vehicles and rooms with furniture. For my run, I included a mix of easy scenes and a few hard ones (crowded, small objects, low light), and avoided landscapes or abstract images, which return almost no detections.

Methods

Both models were trained on the COCO dataset (80 everyday object categories) and run on the same images with the same 0.5 confidence threshold. YOLO (yolo26n, a one-stage detector built for speed) uses the ultralytics library, and Faster R-CNN (ResNet-50 FPN, a two-stage detector) uses torchvision. For each image and model the notebook records inference time (averaged over three runs after a warm-up), the number of objects detected and the detection probabilities. It then extracts extra information from each image with OpenCV: dominant colors (k-means), brightness, contrast, sharpness and edge density, plus an attempt to read text with Tesseract OCR.

Running the notebook

Open the notebook in Google Colab or Jupyter, upload the photos, and run all cells from the top. The first cell installs the needed packages, and the notebook prints the comparison tables and saves them as CSV files in the outputs folder.
