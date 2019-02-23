# Install python. 
Install python 3 from official site / method. 
https://www.python.org/downloads/ , while installing check the option that adds python to path. Also disable path length limit. If will help to have long paths.
# Adding python path 
If you have already installed python try to check which version is setup by running python in terminal. 
In windows do following 
1. Win+R 
2. Type <cmd> 
3. In terminal type `python`
If you see python 3 console starts it implies you have python installed, and accessible. if not proceed with below steps
else go to install virtualenv. 
## Add python path
1. Right click on computer and access properties. Go to advanced settings and then environment variables.
2. Add python3 path to path variables. For more details see this. https://geek-university.com/python/add-python-to-the-windows-path/

## Install virtualenv.
1. Open cmd prompt
2. navigate to directory you would like to work. Typically it is C:\Users\<your username>\source\repos\ . You'll have to make source\repos in your user folder . 
3. In the command prompt type `pip install virtualenv`
4. After successful install you'll have virtualenv to install python packages specific to your work without touching or modifying version in your global python packages. It is highly recommended approach. 

## Create new environment
1. In cmd prompt navigate to folder you wold like to work inside. 
2. Type `virtualenv env` . Here env will be name of folder which virutalenv will make to install/store all your packages.
3. Once virtualenv finishes you should be able to see folder "env".

## Activate the environment
1. To activate implies that you want python in the isolated environment defined by env. This can be achieved by running activate script found in "env/scripts/"
2. As you'll see there are many activate variations. The one we are looking for can be used by typing 
`env/scripts/activate`. 
3. Now you should be seeing something like (env)C:\Users\<username>\Source\activate\

## Installing packages 
1. To get started lets install following common packages. 
Jupyter notebook -> Browser based interface to run interactive python. Very useful for data processing/visualization
Numpy -> Main numerical python pacakage. 
Matplotlib -> Plotting library to create nice plots

2. To install above mentioned packages type following 
`pip install jupyter, nummpy, matplotlib`
Wait for some time and all packages should install smoothly. 

3. You are now all set to start working. 

## Start Jupyter notebook. 
1. From now on whenever you want to fire up jupyter notebook first activate environment. 
2. Type `Jupyter notebook ` in cmd prompt. 
3. This will launch browser and you are now good to go by starting new jupyter notebook. 

## Test. 
1. Type `print('hello world!')
You should be seeing 'hello world' 

#Tips and tricks 
1. To see matplotlib plots inline use
`%matplotlib inline` before plotting this will put plots right in the output cell. 
