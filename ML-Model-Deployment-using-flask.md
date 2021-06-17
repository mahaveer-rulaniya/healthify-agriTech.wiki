**_This project elaborates how Machine Learn Models are deployed on production using Flask API_**


![Flask](https://camo.githubusercontent.com/b0e53f69d4da9e9f9d2c2d2ddbb42d8e11554e29c209dd2d5e0cd7861202298c/68747470733a2f2f6d69726f2e6d656469756d2e636f6d2f6d61782f313736302f312a5a44587a4577577164447775393547333734414d30672e6a706567)

### Prerequisites
- Scikit Learn
- Pandas
- Numpy
- Flask

## Deployment Structure
 This contains four major parts - 
1. model.py - This contains code for our Machine Learning model for prediction.
2. app.py - This contains Flask APIs that receives employee details through GUI or API calls, computes the precited value based on our model and returns it.
3. request.py - This uses the requests module to call APIs already defined in app.py and displays the returned value.
4. templates - This folder contains the HTML template to allow the user to enter employee detail and displays the predicted employee salary.