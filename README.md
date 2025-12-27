# Skin-cancer-detection-
import numpy as np import os import cv2 import tensorflow as tf from tensorflow.keras.models import Sequential from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense from tensorflow.keras.preprocessing.image import ImageDataGenerator dataset_path = "dataset" img_size = 128 batch_size = 32 datagen = ImageDataGenerato
