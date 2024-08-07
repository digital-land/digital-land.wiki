### **Setting up Jupyter Analysis Repository locally on Windows**

#### 1. Download and Install Required Software

Download and install Windows Terminal from [Microsoft Learn](https://learn.microsoft.com/en-us/windows/terminal/get-started). Open Windows Terminal and run the following command to install Ubuntu:

```bash
wsl --install
```

#### 2. Update and Clone Repository

Open the Ubuntu terminal and run:

```bash
sudo apt update
```
Clone the required repository using:

```bash
https://github.com/digital-land/jupyter-analysis.git
```
Navigate to the Cloned Directory:
````bash
cd jupyter-analysis
````
#### 3. Set Up Python Virtual Environment

````bash
python3 -m venv --prompt . .venv --clear --upgrade-deps
source .venv/bin/activate
````

#### 4. Install Jupyter and launch notebook

````bash
pip install jupyter
````

````bash
jupyter notebook
````

### **Convert Jupyter Notebook from .ipynb to .html**

In the browser, Navigate to the Jupyter notebook you wish to convert. Click on `File` and select `Download as` > `HTML`.

### **Add the HTML File to the Repository**

#### 1. Clone the required repository using:

```bash
https://github.com/digital-land/digital-land.github.io.git
```
Navigate to the Cloned Directory:
````bash
cd digital-land.github.io
````
#### 2. Navigate to the Correct Directory
````bash
cd content/analysis
````
#### 3. Create a Folder for Your Notebook

````bash
mkdir name_of_your_notebook
````
#### 4. Add the HTML File
Rename your converted .html file to index.html and move it to the newly created folder:

#### 5.Commit and Push Changes

Your notebook will be hosted at:

https://digital-land.github.io/analysis/name_of_your_notebook/

