# AI 100 Homework 4

Disclaimer: The Google Colab notebook used in this homework assignment was modified from [a tutorial notebook](https://github.com/x4nth055/pythoncode-tutorials/blob/a25e9d22cc9141958d28f71748f3b939ca36e7d0/machine-learning/image-captioning/ImageCaptioning_PythonCode.ipynb) provided by [ThePythonCode](https://thepythoncode.com/).

In this homework, you’ll explore the capabilities and limitations of a GPT-based image captioning model. Rather than using something like ChatGPT’s image captioning feature, you’ll be interacting with a custom-built system in Google Colab that was trained on a publicly available dataset (don’t worry, you don’t need to understand the code). This will allow you to dig a bit deeper and play with the model and training dataset in ways that you wouldn’t be able to with ChatGPT.

Follow the below steps, and prepare a document answering the questions. **Submit your document as a PDF to Canvas.**

If you encounter errors while working with Google Colab, refer to the Troubleshooting section at the bottom of this document.

## Submission Format

Please follow the submission format outlined [here](../../submission-format.md).

## Generating captions

1. Open the Google Colab notebook here:\
\
<https://colab.research.google.com/drive/1cD-thfoJd1QO8k6CT9e2QnbXZKcc4UzV>

2. Click the run button in the first code cell, titled "Initialize data and models", to load and initialize the pretrained model.\
\
![Screenshot of the run button in the first code cell.](figs/run-code-cell.png)

3. It may present a warning message stating that the notebook was not authored by Google. That's because it was authored by us. Click the "Run anyway" button.\
\
![Screenshot of the Run Anyway button.](figs/run-anyway.png)

4. Wait a few minutes until the code cell finishes executing. You'll know that's finished when the a green checkmark appears next to the run button:\
\
![Screenshot of the green checkmark and timestamp that appears to the left of the code cell after the code cell is done executing.](figs/checkmark.png)

5. Scroll down and run the second code cell, titled "Generate Caption":\
\
![Screenshot of the run button in the second code cell](figs/run-code-cell-2.png)

6. Wait a few seconds for the code cell to finish executing. When it's done, it should display an image pulled from the web along with the model’s generated caption for the image and the amount of time that it took to generate the caption.

    - **(1.5 pts) Question 6.a: What caption did the model generate for the image?**

7. Find another image online (don’t exit out of Google Colab yet; search for your image in a separate tab or window). The image can be whatever you want it to be so long as it’s appropriate. Right click on the image in your browser. There should be an option to copy its image address / URL; click on it. For example:\
\
![Screenshot of the "Copy image address" button in the right-click menu for an image in Google Chrome.](figs/copy-image-address.png)\
\
(If you don't see an option to copy the image's address, you might instead see an option to open the image in a new tab. If you click on that option, the image will load in a standalone tab, and you may then be able to copy its address from your browser's address bar).

8. Back in Google Colab, delete the URL in the second code cell (the one between the quotation marks) and replace it with the one that you just copied. In other words, rewrite the second line in the code cell as follows:\
\
`get_caption("PASTE URL HERE")`\
\
Replace `PASTE URL HERE` with the image address that you copied a moment ago (keep the quotation marks---they’re important).

9. Rerun the second code cell by clicking the run button again. It should display the image along with a generated caption and the amount of time that it took to generate it.

    - **(1.5 pts) Question 9.a: Provide a screenshot of Google Colab showing your selected image and the generated caption (if you’re using a Windows computer, you can use the snipping tool to take screenshots; if you’re using a Mac, refer to [Apple's documentation](https://support.apple.com/en-us/102646))**.

## Exploring the training set

Unlike ChatGPT, this image captioning model was not trained on an extremely large corpus of images scavenged from the internet. Rather, it was trained on the much smaller (but still relatively large) [MS COCO (Common Objects in Context) dataset](https://cocodataset.org/#home). Of course, this means that it's not as good at captioning images as ChatGPT is, but it allows us to easily explore the dataset and understand how it affects the model's capabilities and limitations.

10. Navigate to the MS COCO dataset exploration page here:\
\
<https://cocodataset.org/#explore>

11. You should see a bunch of icons that you can click on. Each icon represents a class (i.e., a category) of objects contained in the dataset. Clicking on one will add it to the search box. Clicking "search" will then show you examples of images from MS COCO that contain all of the selected object classes (if there aren’t any images that contain all of the selected object classes, then nothing will come up; it’s usually easiest to just search for one class at a time).

    - **(1.5 pts) Question 11.a: On the MS COCO exploration page, the object class icons are organized into groups. All of the animals are grouped together. What 10 animal classes does the MS COCO dataset contain?**

12. Although MS COCO is a semi-large dataset, there are clearly many kinds of objects that it doesn’t contain. On the internet, find an image of a species of animal that’s not represented in the MS COCO dataset. Following the same process as before, copy its image address, replace the URL in the second code cell in Google Colab with the selected image's URL, and have the model try to generate a caption for it.

    - **(1.5 pts) Question 12.a: Provide a screenshot of Google Colab showing your selected image and the generated caption.**

    - **(1.5 pts) Question 12.b: Comment on the caption generated by the model. Is it a "good" caption? Why or why not? (e.g., is it incorrect? Is it vague?)**

13. Some context: Objects whose classes aren’t represented in the training dataset (e.g., animal species other than the 10 contained in MS COCO) are said to be **out-of-distribution**. It’s clear that the image captioning model is not capable of generating specific, correct captions for out-of-distribution images. One simple strategy to avoid this issue is the "train on everything" strategy, which involves training the model on a massive dataset containing as much data and variation as possible (so that fewer images are out-of-distribution). For example, ChatGPT was trained on a massive corpus of data scavenged from much of the internet. This strategy works surprisingly well, but it has some downsides.

    - **(1.5 pts) Question 13.a: What’s one downside to this "train on everything" strategy?**

14. Even if an image is **in-distribution** (i.e., its class is represented in the training dataset), the model can still fail to caption it correctly for various reasons (sometimes unpredictably). Have the model generate a caption for this image:\
\
<https://engineering.oregonstate.edu/sites/engineering.oregonstate.edu/files/styles/profile_image/public/2023-04/profile-liang-huang.jpg?itok=tSe_kVag>

    - **(1.5 pts) Question 14.a: What caption did the model generate? In what way(s) is the caption incorrect? Comment on <u>why</u> you believe the model made the mistake(s) that it did.**\
    \
    (Hint: Is there bias in the training dataset?)

## Discussion of real-world applications

15. Now that you have explored the image captioning model's capabilities and limitations, think about how a model like this could be used in the real world.

    - **(1.5 pts) Question 15.a: Describe a real-world application that this image captioning model could be used for.**

    - **(1.5 pts) Question 15.b: Suppose the model is used in the real-world application that you described above. In that setting, comment on a possible consequence of the model captioning an image incorrectly.**

## Hardware acceleration

Whenever you generate a caption for an image using the image captioning model, it displays a message stating the amount of time that it spent generating the caption (this message appears immediately under the caption itself). To be clear, it only includes time that the model spent actually generating the caption---it does not count the time spent loading the image from the web, preprocessing the image, decoding the output, etc.

This is a nice feature since it lets us easily compare the model's speed using different kinds of hardware. So far, you've been using a T4 GPU. Let's compare its speed to that of a CPU.

16. We'll start by generating a caption on the GPU again just for a baseline. Following the same steps as in the previous sections, rewrite the second code cell and rerun it to generate a caption for the following image:\
\
<http://images.cocodataset.org/test-stuff2017/000000009384.jpg>

    - **(0.75 pts) Question 16.a: How long did the model take to generate the caption of the image? Provide a screenshot of the message indicating the time.**

17. Now, in the second code cell, replace `get_caption` with `get_caption_cpu`, leaving the URL the same. It should look like this:\
\
`get_caption_cpu("http://images.cocodataset.org/test-stuff2017/000000009384.jpg")`

18. Rerun the second code cell. This time, it will generate the caption using the CPU instead of the GPU. It will take a couple of extra seconds to move the image captioning model to the CPU (and then back to the GPU when it's done), but that time will be ignored in the printed message.

    - **(0.75 pts) Question 18.a: How long did the model take to generate the caption using the CPU? Provide a screenshot of the message indicating the timing.**\
    \
    (Hint: The CPU should be noticeably slower than the GPU)

## Troubleshooting

Occasionally, running a code cell in Google Colab can fail and produce an error message. This usually only happens if you do something unexpected that confuses the notebook. For example, if you start running the first code cell and then immediately cancel it by clicking the stop button, you may encounter errors the next time you try to run it:

![Screenshot of an example of an error message that could appear in a code cell's output when running it](figs/example-error.png)

Also, errors can occasionally occur that are out of your control. For example, Google Colab is a public, shared platform, and it only has so many computing resources to go around. If your notebook is found to be using too many resources (e.g., too much GPU time), Google Colab may suddenly (and unpredictably) take those resources away from you so that they can be redistributed to other users / notebooks with higher priority (e.g., premium / professional users). That can also cause errors to appear when running code cells.

If you encounter any errors during this assignment, complete the following steps:

1. Restart the runtime environment by clicking "Runtime" -> "Restart session" in the menu bar:\
\
![Screenshot of the Restart Session button within the Runtime dropdown menu in Google Colab.](figs/restart-session.png)\
\
This restarts your runtime environment to its initial state, re-requesting any computing resources that might have been taken away from you, unloading previously imported libraries, and so on.

2. Make sure that your notebook still has access to a T4 GPU. You can confirm this by clicking "Runtime" -> "Change runtime type" and verifying that the "T4 GPU" button is selected:\
\
![Screenshot of the T4 GPU radio button, showing that it has been selected](figs/change-runtime-type.png)

3. Rerun the first code cell in the notebook, which will re-import the necessary libraries, reinitialize the model, and so on.
