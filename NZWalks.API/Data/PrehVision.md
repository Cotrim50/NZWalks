# Preh Vision

## Overview

**Preh Vision** is a vision inspection module integrated into the PrehAppSuite, designed to perform automated image-based validation using industrial vision algorithms powered by **HALCON**.

The module allows users to configure and calibrate the vision system through **Teaching**, defining the necessary parameters and models for inspection. Once configured, the system supports both **Offline Testing** and **Self Tests** to validate image characteristics such as model matching, contours, regions, and color features. These tests are used to ensure that captured images meet predefined expectations in industrial or production environments.

## Requirements

To run the **Preh Vision** module, the following requirements must be met:

- Valid HALCON license file (`license_XXXXXX.dat`) on folder `C:\Program Files\MVTec\HALCON-20.11-Steady\license`.


## Self Test


The **Self Test** module is designed to validate the performance and reliability of the vision system by executing predefined inspection configurations on selected images.

It allows users to create, execute, and manage test scenarios that simulate real inspection conditions, ensuring that the system produces consistent and accurate results before deployment or during validation phases.

![selftest1](images/selftest1.png)

- **Create Self Test** → Allows users to define a new test configuration by selecting an image, image settings and the required inspection parameters.
- **Perform Self Test** → Enables the execution of existing Self Tests and displays the analysis results.
- **Edit/Delete Self Test** → Provides the ability to modify or remove existing Self Test configurations.

### Create Self Test

This step is typically used during system setup or when introducing new inspection criteria.

This menu allows the user to create a new Self Test that will be stored in the database, along with its associated image, workstation, and image settings.

![alt text](images/image.png)

The user can load an image and select the corresponding workstation and image settings that already exist in the database (if none exist, they can be created in the [Teaching](#teaching) menu), as well as configure the shutter, gain, light setup (on/off), sample type, and error description. The error description is purely descriptive and can be used to identify the reason why a part is classified as **NOK**.

![alt text](images/image-2.png)

Once all fields are filled, the user can save the Self Test, which will then be stored in the database.


### Perform Self Test

Enables the execution of existing Self Tests and displays the analysis results.
During execution, the system processes the selected tests using HALCON algorithms and evaluates the output against expected values, indicating whether each test passes (**OK**) or fails (**NOK**).
This functionality is mainly used for validation and verification of system behavior.

The window initially presents the list of all Self Tests (by default, all are selected to run). 

![alt text](images/image-5.png)

Each Self Test item shows the image settings associated, the sample type, the workstation associated, and other parameters. On the right, the image that will be tested is displayed.

![perform_selftest1](images/perform_selftest1.png)

The top bar has the following buttons:

- **Perform Test** – runs all selected Self Tests.
- **Load Models** – loads vision models from the local disk.
- **Ignore Models** – ignores vision models during execution.
- **Select All** – selects all filtered Self Tests.
- **Deselect All** – deselects all filtered Self Tests.
- **Filter** – filters the list of Self Tests by workstation.

![perform_selftest2](images/perform_selftest2.png)

After pressing *Perform Test*, the window displays the list of executed Self Tests. On the left, each item is marked in green if the obtained result matches the **Sample Type** (expected result), or in red if the result differs from the **Sample Type** (unexpected result). At the top, an overall summary is displayed, showing the number of expected and unexpected results.

![alt text](images/image-7.png)

On the right side of the window, the tested image is displayed with a red contour highlighting the AOI (Area of Interest) of the Self Test.  
Next to it, detailed information about the Self Test is shown, including image settings, sample type, and workstation. If the expected result is **NOK**, the *Error Description* defined in the [Create Self Test](#create-self-test) menu is also displayed.

At the bottom, several tables present the AOI parameters, model results, and region results, as well as additional tables for each detected region.

If any value is outside the expected limits, the corresponding row in the table is highlighted in red in the Results area. If another type of error occurs, a message is displayed at the top of the window.

### Examples of Self Test Results

#### Model

In this scenario, no errors were detected and, since the *Sample Type* is **OK**, the result is expected (marked in green).

![alt text](images/image-10.png)

In this scenario, the model is missing, therefore no evaluation is performed and the result is classified as an *Unexpected Result* (marked in red).

![alt text](images/image-9.png)

In this case, the *Sample Type* is **OK** and no values are out of bounds, so the result is expected (marked in green). However, it is indicated that the *Shutter* parameter of the Self Test differs from the one defined in the Image Settings.

![alt text](images/image-11.png)

In this case, as the *Contour Count* is out of bounds, the evaluation is not performed and an error is displayed at the top. Since the expected result is **OK**, the result is classified as unexpected (marked in red).

![alt text](images/image-13.png)

In this case, since the limits for *Regions Count* are negative, this parameter is ignored and a message is shown in the table. The result is expected (marked in green).

![alt text](images/image-12.png)

In this case, the *Sample Type* is **NOK**. The area of the first region is out of bounds, therefore the result is considered expected (marked in green).

![alt text](images/image-14.png)

In the case, the *Ignore Models* option is selected, the evaluation is made without the models and a message is show in the Model Results area, as shown below.

![alt text](image.png)

### Edit/Delete Self Test

Provides the ability to modify or remove existing Self Test configurations. Users can update parameters, change images, or delete outdated tests to keep the system aligned with current requirements and maintain an organized test environment.

In this menu, the window displays a list of all available Self Tests on the left, while on the right it is possible to edit their parameters.

![alt text](images/image-3.png)

By selecting an item from the list, the fields on the right are populated, allowing the user to modify any parameters, including the image. To save the changes, simply click the *Update Self Test* button. To delete the Self Test and its associated image from the database, click *Delete Self Test*.

![alt text](images/image-4.png)


