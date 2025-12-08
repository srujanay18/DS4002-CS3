# DS4002-CS3
# SpotCheck: Friend or Foe? (DS4002 Case Study)
This case study is a hands-on project to apply foundational Data Science and Machine Learning concepts, specifically Image Classification and Transfer Learning, to solve a real-world ecology problem in our own community. 

**The Goal:** Build a machine learning model (a Convolutional Neural Network or CNN) that can accurately classify images of the native, Nine-Spotted Ladybug (Coccinella novemnotata) and the harmful, invasive Asian Lady Beetle (Harmonia axyridis). This distinction is critical for helping communities protect the native species.


# Repository Structure
```markdown
DS4002-CS3/
├── Data/
│ ├── Coccinella_novemnotata.zip
│ ├── Harmonia_axyridis.zip
├── Scripts/
│ ├── SpotCheck_code.ipynb
├── Supplemental Materials/
│ ├── References/
│ │ ├── Context
| | | ├── Asian Lady Beetle_ What They Are and How to Get Rid of Them.pdf
| | | ├── Asian Lady Beetles_ Friendly or Fake Ladybug_.pdf
| | | ├── Could Ladybugs Save The World_ The Hidden Heroes of Your Garden - Earth Day.pdf
│ │ └── Technical
| | | ├── NIPS-2012-imagenet-classification-with-deep-convolutional-neural-networks-Paper.pdf
| | | ├── Transfer Learning Guide_ A Practical Tutorial With Examples for Images and Text in Keras.pdf
| | | ├── What is MobileNetV2_ Features, Architecture, Application and More.pdf
├── Hook Document.pdf
├── README.md
└── SpotCheck Rubric.pdf
```

### Data/ 
This is where all the image datasets are stored for both species 

### Scripts/
This folder holds all the code used to run the data science pipeline

### Supplemental Materials/References/
This folder contains all the necessary documents to understand the context and technical information behind replicating this case study

### Hook Document.pdf
This pdf sets the scene of the project and provides background context as to why this classification task is important 

### README.md
This file contains the information on how to get started on the case study

### SpotCheck Rubric.pdf
This pdf provides a rubric for individuals to successfully complete the case study


# Instructions for Replication
## Step 1: Understand the Project
**1. Read the Hook:** Start by reading the Hook Document.pdf to understand the problem and scenario of the case study

**2. Read the References:** Go through the supplemental materials folder to read up on contextual and technical references to build the key knowledge needed to conduct the study

**3. Review the Rubric:** Thoroughly read the SpotCheck Rubric.pdf to know what is expected to complete a successful case study

## Step 2: Prepare the Data
**1. Download Datasets:** Download the Coccinella_novemnotata.zip and Harmonia_axyridis.zip files prior to opening the Scripts folder

## Step 3: Run the Code
**1. Run the Code:** In the Scripts folder, after uploading the zip dataset files to the Google Colab session, run the code blocks in the SpotCheck_code.ipynb file to create and evaluate the model. 
