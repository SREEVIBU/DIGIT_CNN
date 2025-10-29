 ## APPLICATION :   https://digitcnn-mqvf98b9kmppc5jdrtthtg.streamlit.app/


🧠 Digit Recognizer using CNN (Deep Learning + Streamlit)
📘 Overview

This project is a handwritten digit recognition system built using a Convolutional Neural Network (CNN) trained on the MNIST dataset.
The trained model is integrated into a Streamlit web app, allowing users to draw digits (0–9) on an interactive canvas and get real-time predictions.

🧩 Features

✅ Train a CNN model on handwritten digit data (MNIST)
✅ Save and load the model (.keras or .h5) format
✅ Interactive Streamlit app with a drawable canvas
✅ Real-time digit prediction with confidence score
✅ Visual confidence chart for all 10 digits
✅ View preprocessed 28×28 image sent to the model

🏗️ Project Structure
📁 Digit_Recognizer/
│
├── Digit_recognizer_CNN (1).ipynb    # Model training notebook
├── cnn_digit_model.keras             # Saved trained model
├── app.py                            # Streamlit web application
├── requirements.txt                  # Required Python packages
└── README.md                         # Project documentation

⚙️ Installation & Setup

Clone or copy the project folder

cd "C:\Users\SREEVIBU\OneDrive\Desktop\Digit recogniser"


Install dependencies

pip install tensorflow streamlit numpy pandas pillow matplotlib streamlit-drawable-canvas


Verify model file
Make sure you have cnn_digit_model.keras in the same folder as app.py.
If not, open your training notebook and save it using:

model.save("cnn_digit_model.keras")


Run the Streamlit app

streamlit run app.py

🧮 Model Accuracy (from Notebook)

Add this snippet at the end of your training notebook to find accuracy:

test_loss, test_accuracy = model.evaluate(x_test, y_test, verbose=1)
print(f"✅ Test Accuracy: {test_accuracy * 100:.2f}%")
print(f"🧮 Test Loss: {test_loss:.4f}")

✍️ How to Use the App

Run the app:

streamlit run app.py


Draw any digit (0–9) on the black canvas using your mouse or touchscreen.

Click the 🚀 Predict Digit button.

View:

Predicted digit

Confidence percentage

Probability bar chart

Model input preview (preprocessed 28×28 image)

📊 Model Architecture

Typical CNN structure used in this project:

Conv2D(32, (3,3), activation='relu')
MaxPooling2D(2,2)
Conv2D(64, (3,3), activation='relu')
MaxPooling2D(2,2)
Flatten()
Dense(128, activation='relu')
Dropout(0.3)
Dense(10, activation='softmax')

🧠 Tips to Improve Accuracy

Train longer (more epochs, e.g. 20–25)

Use BatchNormalization and Dropout

Apply data augmentation

Ensure grayscale normalization (/255.0)

Use Adam optimizer with proper learning rate

🧰 Requirements

Python 3.9+

TensorFlow 2.9+

Streamlit 1.20+

Numpy, Pandas, Pillow, Matplotlib

streamlit-drawable-canvas

🏁 Conclusion

This project successfully demonstrates the power of Convolutional Neural Networks (CNNs) in performing handwritten digit recognition with high accuracy.
By training the model on the MNIST dataset, the CNN effectively learns to identify digit patterns from raw pixel data.

The integration of Streamlit and streamlit-drawable-canvas provides an intuitive and interactive web interface, allowing users to draw digits in real-time and instantly view predictions along with model confidence levels.

This end-to-end implementation—from model training to deployment—highlights key aspects of a deep learning workflow:

Data preprocessing and normalization

Model design, training, and evaluation

Model saving and loading

Real-time deployment through a user-friendly web app

Overall, the project showcases how deep learning models can be applied to practical, interactive applications.
Future improvements can include expanding to multi-digit recognition, optimizing model performance, or experimenting with transfer learning for handwritten text recognition.
