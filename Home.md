# 🏠 ResumePortfolioBuilder Wiki

Welcome to the official wiki for **ResumePortfolioBuilder** – a professional, ATS-optimized desktop resume builder developed using JavaFX. This application helps you create visually stunning resumes that are also designed to pass Applicant Tracking Systems (ATS) with ease.

## 📚 Table of Contents

* [🔧 Installation Guide](#-installation-guide)
* [🚀 Getting Started](#-getting-started)
* [✨ Features Overview](#-features-overview)
* [🎨 Customization Options](#-customization-options)
* [🐞 Troubleshooting](#-troubleshooting)
* [📦 Building from Source](#-building-from-source)
* [🤝 Contributing](#-contributing)
* [📧 Support & Contact](#-support--contact)

## 🔧 Installation Guide

### System Requirements

* Windows 10 or later (64-bit)
* Java JDK 21 or higher
* 4 GB RAM or more
* 500 MB free disk space

### Steps to Install

1. Download the latest `.exe` installer from the Releases page.
2. Run the installer and follow the prompts.
3. Launch the app via Start Menu or Desktop Shortcut.

💡 For detailed setup and usage instructions, refer to the included `README.txt`.

## 🚀 Getting Started

1. Open the application.
2. Click on **New Resume** to start building.
3. Fill in your details via the form-driven interface.
4. Choose a professional template.
5. Preview and export your resume as a PDF.

## ✨ Features Overview

* **ATS-Optimized Resume Creation**
  * Keyword and formatting guidance
  * Built-in ATS tips panel
* **Live Preview Mode**
  * Real-time updates as you type
* **Professional PDF Export**
  * High-quality, print-ready files
* **Modern UI**
  * Beautiful dark/light themes with toggle
  * Persistent theme preference
* **Template Management**
  * Save and apply reusable resume layouts
* **Auto-Save**
  * Background saving to prevent data loss

## 🎨 Customization Options

### Templates

* Save a filled resume as a `.json` template.
* Load templates from within the app using the **Load Template** button.

### Themes

* Light and dark themes are available from the settings panel.
* You can customize themes by editing the CSS files in `src/main/resources/styles`.

## 🐞 Troubleshooting

**Issue:** App doesn't launch  
**Solution:** Ensure Java 21+ is installed. Run `java -version` in terminal.

**Issue:** JavaFX modules not found  
**Solution:** Verify correct Maven and JavaFX setup in `pom.xml`.

For more issues, see the Troubleshooting section in the README.

## 📦 Building from Source

### Requirements

* Java 21+
* Maven 3.6+
* Git

### Build Steps

```bash
git clone https://github.com/AnkeshGG/ResumePortfolioBuilder.git
cd ResumePortfolioBuilder
mvn clean install
```

To run:

```bash
mvn javafx:run
```

To generate `.jar`:

```bash
mvn package
```

## 🤝 Contributing

We welcome contributions of all kinds—bug fixes, feature suggestions, or documentation improvements.

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with a clear description

See Contributing Guide for full instructions.

## 📧 Support & Contact

* **GitHub**: [AnkeshGG](https://github.com/AnkeshGG)
* **Email**: ankeshkumar851@gmail.com
* **Issues**: [GitHub Issues Page](https://github.com/AnkeshGG/ResumePortfolioBuilder/issues)