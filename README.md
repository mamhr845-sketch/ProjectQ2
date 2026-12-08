
# Yearbook Photo Editor

**Student Name:** Malak

## 1. Project Description

The Yearbook Photo Editor is a Python program that allows users to edit images using different editing options. It was created using OpenCV and Matplotlib. The program is designed to be simple and easy to use through a numbered menu.

## 2. Features

The program includes the following editing options:

1. **Resize Image:** Changes the size of the image.
2. **Rotate Image:** Rotates the image 180 degrees.
3. **Grayscale:** Converts the image into black and white.
4. **Add Caption:** Adds text to the image.
5. **Adjust Brightness:** Makes the image brighter or darker.
6. **Yearbook Portrait Preset:** Applies multiple edits together.

Users can also:
- Preview their edited images.
- Choose different editing options without restarting the program.
- Give each edited image its own filename.
- Exit the program using the menu.

## 3. Adjustable Setting

The brightness option allows users to enter a value between -100 and 100.

- Positive values make the image brighter.
- Negative values make the image darker.
- Zero keeps the original brightness.

The program checks that the user enters a valid number within the allowed range.

## 4. Preset

The Yearbook Portrait preset combines three editing steps in this order:

1. Resize the image.
2. Increase the brightness by 30.
3. Convert the image to grayscale.

This creates a smaller, brighter, black-and-white portrait.

## 5. Tools and Libraries

The project was created using Python and the following libraries:

- **OpenCV (cv2):** Used for image editing, resizing, rotating, adding text, and adjusting brightness.
- **Matplotlib:** Used to display and preview edited images.

## 6. How to Run the Program

1. Open the project in Google Colab.
2. Make sure the required libraries are available.
3. Upload the image file named `Lillies.jpeg`.
4. Run the code.
5. Choose an editing option from the menu by entering its number.
6. Follow the instructions on the screen.
7. Enter a filename when asked to save the edited image.
8. Choose option 7 to exit.

## 7. Testing

The following test cases are required to check that the program works correctly.

| Test | Expected Result |
|---|---|
| Portrait image | The program should edit and display the image correctly. |
| Landscape image | The program should edit and display the image correctly. |
| Change the same setting twice | The program should allow the user to adjust the setting again. |
| Missing image | The program should display an error message if the image cannot be found. |
| Invalid menu choice | The program should display an error message for an invalid choice. |

## 8. Error Handling

The program includes error handling for:
- Invalid menu choices.
- Non-numeric brightness values.
- Brightness values outside the allowed range.
- Images that cannot be loaded.

## 9. Contribution

This project was completed individually by Malak. I worked on the Python code, image editing features, menu system, preset, and saving edited images.
