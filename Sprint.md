## August 15th

#### Goal
- Completed
  - [x] Generate a DNN for regression.
    - Generated a DNN pipeline that learns and predicts drone distance
  - [x] Define the end application(classification/regression/segmentation)
    - Stick to drone application for now and expand in the later sprints
  - [x] Gather parameters that could be varied in blender
    - Object
    - Distance
    - Environment and lighting (combined)
    - Additional object
    - Camera blur
  - [x] Gather sample requirements from test engineer
    - Added sample BDDs
  - [x] Create bpy functions to vary the parameters
  - [x] Generate dataset by randomly varying all parameters

- Stretch goals
  - [x] Train the DNN with generated dataset
  - [x] Create corner case test dataset
  - [x] Create BDD steps to create corner case dataset and test the prediction of DNN

- Not completed
  - [ ] Final proposal
  - [ ] Run in cluster
    - Training and predicting doesn't take so long. Hence used personal machine
  - [ ] Use scheduler, augmentation and optimizers
  - [ ] Comparison of loss functions (metrics)

## July 15th

#### Goal
- Report
  - [ ] Final proposal
- Definitions
  - [ ] Define the end application(classification/regression/segmentation)
  - [ ] Gather parameters that could be varied in blender
  - [ ] Gather sample requirements from test engineer
  - [ ] Define the DNN to be used in production
- Technical
  - [ ] Run in cluster
  - [ ] Use scheduler, augmentation and optimizers
  - [ ] Create bpy functions to vary the parameters
  - [ ] Generate dataset by randomly varying all parameters
  - [ ] Comparison of loss functions (metrics)
- Stretch goals
  - [ ] Log the useful data to Neptune AI
  - [ ] Map requirements to generate dataset in an easy-to-access way
  - [ ] Test the model with the generated dataset and verify the results

## June 15th

#### Goal

- [x] Draft proposal 
- [x] Summary of AI testing -> to be used in the introduction update wiki
- [x] Goal of RnD write 1 paragraph 
- [x] Do something with technical requirement like blender
- [x] Use python/cpp modules instead of jupyter notebooks, in one automated pipeline (pytorch template), with online logging
  - \<defining the model and tasks on DNN\>
- [x] Create one simple DSL
- [ ] Presentation - What is the problem and why is it important?
- [x] Update Readme

## May 16th 

#### Goal

- [ ] Draft proposal 
- [ ] Summary of AI testing -> to be used in the introduction update wiki
- [ ] Goal of RnD write 1 paragraph 
- [ ] Do something with technical requirement like blender 

#### Log

Before testing the model with synthetic datasets, we have to prove that blender can generate good synthetic datasets similar to real world. So we try to recreate images in blender similar to the ones in the training data, and test the model with the recreated synthetic images expecting to get good results.

(or)

We train the model using the training datasets and some synthetic datasets. 

#### Weekly Meeting Notes

##### May 4th

* Research Questions:

  * (How can we test a DNN if it is doing what it is supposed to do?)
  * What are the configurable parameters in blender? What is the impact of it on testing?
  * What meta-model is to be used for testing?

* Research Questions to be answered on proposal:

  * How are classical software and AI software tested? How are they both different from each other?

* Model to model transformation: Rules/criteria -> blender script