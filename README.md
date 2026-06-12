# encryption-decryption-of-a-image
# Image Encryption and Decryption using Python

## Overview

This project is a simple Image Encryption and Decryption tool built using Python and the Pillow (PIL) library. It secures images by modifying the RGB values of each pixel using a secret key. The same key is required to decrypt the image and restore the original content.

## Features

* Encrypt images using a user-defined key.
* Decrypt encrypted images using the same key.
* Simple and beginner-friendly implementation.
* Uses pixel manipulation techniques for image security.

## Technologies Used

* Python
* Pillow (PIL) Library

## How It Works

### Encryption

Each pixel's Red, Green, and Blue (RGB) values are increased by the secret key value and wrapped within the range 0–255 using the modulo operator.

### Decryption

The same key is subtracted from each RGB value to recover the original image.

## Installation

1. Install Python.
2. Install Pillow:
   pip install pillow

## Usage

1. Place the image file in the project folder.
2. Run the program:
   python image_encrypt.py
3. Choose:

   * encrypt
   * decrypt
4. Enter the key value.
5. The encrypted or decrypted image will be saved automatically.

## Example

* Original Image: nature.jpg.jpeg
* Encrypted Image: encrypted.jpg
* Decrypted Image: decrypted.jpg

## Learning Outcomes

* Understanding image processing basics.
* Working with pixel manipulation.
* Using Python libraries for multimedia applications.
* Implementing a simple encryption concept.

## Future Improvements

* Password-based encryption.
* Support for multiple image formats.
* GUI interface using Tkinter.
* Stronger encryption algorithms such as AES.

## Author

Sai Ballari
Cybersecurity, Blockchain & IoT (CIC)
