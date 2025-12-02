![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Cyber Security](https://img.shields.io/badge/Cyber-Security-red)
![License](https://img.shields.io/badge/License-MIT-yellow)





🛡️ Ransomware Detection System Using Machine Learning

This project is a machine-learning–based ransomware detection system that monitors real-time file activity and classifies it as normal or ransomware behavior using a trained Random Forest model. It includes dataset generation, model training, live folder monitoring, alert logging, and automated email notifications when suspicious activity is detected.

🚀 Features

✅ Simulated ransomware & normal behavior dataset generation

✅ Machine learning model training using Random Forest

✅ Real-time folder monitoring

✅ Automatic ransomware detection

✅ Alert logging to a file

✅ Email notification on detection

✅ Simple, modular Python scripts

🛠️ Technologies Used

Python

Pandas & NumPy

Scikit-learn

Joblib

SMTP (Email Alerts)

JavaScript (for demo UI script)

📁 Project Structure
├── create_dataset.py        # Generates simulated ransomware dataset
├── ransomware_data.csv     # Generated dataset
├── train_model.py          # Trains and evaluates ML model
├── ransomware_model.pkl   # Trained model file
├── file_monitor.py         # Real-time folder monitoring & detection
├── alerts.log              # Log file for detected ransomware activity
├── basic_script.js         # Sample JavaScript script (demo)
└── README.md               # Project documentation

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name

2️⃣ Install Required Packages
pip install pandas numpy scikit-learn joblib

3️⃣ Generate Dataset
python create_dataset.py

4️⃣ Train the Model
python train_model.py

5️⃣ Update Folder Path & Email in file_monitor.py

Edit:

folder_to_monitor = "YOUR_FOLDER_PATH"
EMAIL_SENDER = "your_email@gmail.com"
EMAIL_PASSWORD = "your_app_password"
EMAIL_RECEIVER = "receiver_email@gmail.com"

6️⃣ Start Monitoring
python file_monitor.py

📊 Dataset Details

The system uses four main features:

time_to_modify – Time taken to modify files

num_files_modified – Number of files changed

cpu_usage – CPU usage percentage

disk_usage – Disk activity percentage

Labels:

0 → Normal Activity

1 → Ransomware Activity

🚨 How Detection Works

The system monitors a selected folder every few seconds.

When a new file is added, it simulates system behavior parameters.

The trained ML model predicts whether the activity is Normal or Ransomware.

If ransomware is detected:

An alert is saved to alerts.log

An email notification is sent to the administrator

📬 Sample Alert Output
ALERT! Ransomware detected in C:/Users/.../test_folder/example.txt

⚠️ Disclaimer

This project is intended for educational and academic purposes only. It uses simulated ransomware behavior, not real malware. Do not deploy in a production environment without proper security validation.

🤝 Contributing

Contributions, improvements, and feature ideas are welcome!
Feel free to fork this repository and submit a pull request.

⭐ Acknowledgment

Created as a cybersecurity and machine learning demonstration project for ransomware detection.
🔮 Future Enhancements

🔐 Integration with real system resource monitoring

🌐 Web-based dashboard for live monitoring

📈 Real-time graphs and analytics

🧠 Deep Learning–based ransomware detection

📂 Automatic file quarantine system

📲 SMS/Push notification support

🖥️ Cross-platform support (Linux & macOS)

📜 License
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
***


sample result

Model Accuracy: 96%
Precision: 0.95
Recall: 0.96
F1-Score: 0.95
