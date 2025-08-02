Download Link: https://assignmentchef.com/product/SOLVED-Eece5644-assignment-4

<p>Question 1 (50%)<br/>
Train and test Support Vector Machine (SVM) and Multi-layer Perceptron (MLP) classifiers<br/>
that aim for minimum probability of classification error (i.e. we are using 0-1 loss; all error instances are equally bad). You may use a trusted implementation of training, validation, and testing<br/>
in your choice of programming language. The SVM should use a Gaussian (sometimes called<br/>
radial-basis) kernel. The MLP should be a single-hidden layer model with your choice of activation functions for all perceptrons.<br/>
Generate 1000 independent and identically distributed (iid) samples for training and 10000 iid<br/>
samples for testing. All data for class l ∈ {−1,+1} should be generated as follows:<br/>
x = rl<br/>
<br/>
cos(θ)<br/>
sin(θ)<br/>
<br/>
+n (1)<br/>
where θ ∼ Uni f orm[−π,π] and n ∼ N(0,σ<br/>
2<br/>
I). Use r−1 = 2,r+1 = 4,σ = 1.<br/>
Note: The two class sample sets will be highly overlapping two concentric disks, and due<br/>
to angular symmetry, we anticipate the best classification boundary to be a circle between the<br/>
two disks. Your SVM and MLP models will try to approximate it. Since the optimal boundary is<br/>
expected to be a quadratic curve, quadratic polynomial activation functions in the hidden layer of<br/>
the MLP may be considered as to be an appropriate modeling choice. If you have time (optional,<br/>
not needed for assignment), experiment with different activation function selections to see the effect<br/>
of this choice.<br/>
Use the training data with 10-fold cross-validation to determine the best hyperparameters (box<br/>
constraints parameter and Gaussian kernel width for the SVM, number of perceptrons in the hidden<br/>
layer for the MLP). Once these hyperparameters are set, train your final SVM and MLP classifier<br/>
using the entire training data set. Apply your trained SVM and MLP classifiers to the test data set<br/>
and estimate the probability of error from this data set.<br/>
Report the following: (1) visual and numerical demonstrations of the K-fold cross-validation<br/>
process indicating how the hyperparameters for SVM and MLP classifiers are set; (2) visual and<br/>
numerical demonstrations of the performance of your SVM and MLP classifiers on the test data<br/>
set. It is your responsibility to figure out how to present your results in a convincing fashion to<br/>
indicate the quality of training procedure execution, and the test performance estimate.<br/>
Hint: For hyperparameter selection, you may show the performance estimates for various<br/>
choices and indicate where the best result is achieved. For test performance, you may show the<br/>
data and classification boundary superimposed, along with an estimated probability of error from<br/>
the samples. Modify and supplement these ideas as you see appropriate.<br/>
Question 2 (50%)<br/>
In this question, you will use GMM-based clustering to segment a color image. Pick your color<br/>
image from this dataset: https://www2.eecs.berkeley.edu/Research/Projects/<br/>
CS/vision/grouping/segbench/BSDS300/html/dataset/images.html.<br/>
1<br/>
As preprocessing, for each pixel, generate a 5-dimensional feature vector as follows: (1) append row index, column index, red value, green value, blue value for each pixel into a raw feature<br/>
vector; (2) normalize each feature entry individually to the interval [0,1], so that all of the feature<br/>
vectors representing every pixel in an image fit into the 5-dimensional unit-hypercube.<br/>
Fit a Gaussian Mixture Model to these normalized feature vectors representing the pixels of<br/>
the image. To fit the GMM, use maximum likelihood parameter estimation and 10-fold crossvalidation (with maximum average validation-log-likelihood as the objective) for model order selection.<br/>
Once you have identified the best GMM for your feature ectors, assign the most likely component label to each pixel by evaluating component label posterior probabilities for each feature<br/>
vector according to your GMM, similar to MAP classification. Present the original image and your<br/>
GMM-based segmentation labels assigned to each pixel side by side for easy visual assessment<br/>
of your segmentation outcome. If using grayscale values as segment/component labels, please<br/>
uniformly distribute them between min/max grayscale values to have good contrast in the label<br/>
image.<br/>
Hint: If the image has too many pixels for your available computational power, you may<br/>
downsample the image to reduce overall computational needs).</p>

Contact Email: Contact@assignmentchef.com