# Laboratory-Work-4_Improving-CNN-Performance-Using-Regularization
https://colab.research.google.com/drive/1xlGMNsD_e81TlnR9Wg38WZ47kR42_2Uj?usp=sharing
https://docs.google.com/presentation/d/1QLohTKn7EbR5fqqktlS6AAMo-jYD2GLk7PPhKLraobs/edit?usp=sharing

**GUIDE QUESTIONS (Student Explanation & Reflection) A. Model Evaluation Analysis**

**A. Model Evaluation Analysis**

1. Based on the Confusion Matrix and Classification Report, the model did not show any weak-performing classes. All chili categories were classified correctly, with every class receiving a precision, recall, and F1-score of 1.00. The confusion matrix also confirmed this because all predictions appeared on the diagonal, meaning there were no incorrect classifications.
2. The precision, recall, and F1-score values were consistent across all classes. Since every metric reached 1.00, it shows that the model was able to correctly identify all chili types without producing false positives or false negatives during validation.
3If a model has low recall, it means that many actual samples of a class are being missed and predicted as another category. In image classification, this would lead to a high number of false negatives. For example, if the recall for the Wasabi class were low, some Wasabi images could be incorrectly predicted as a different chili type.
4. Accuracy measures how many predictions were correct overall, while AUC measures how well the model separates one class from another across different probability thresholds. In this project, both the accuracy and AUC score reached 1.0, which indicates that the model performed extremely well in distinguishing all chili categories.

**B. Model Improvement**

5. Data augmentation improved the model’s ability to generalize. By applying transformations such as rotation, zooming, and flipping, the model learned to recognize chili images under different conditions. After augmentation, the validation accuracy quickly became stable at 100%, showing that the model adapted better to unseen images.
6. Batch Normalization played an important role in improving the model. It helped stabilize the learning process by normalizing the outputs of each layer before passing them to the next one. This reduced training instability, sped up convergence, and also helped reduce overfitting.
7. Dropout layers were added before the final dense layers to reduce overfitting. During training, dropout randomly disables some neurons so the model does not rely too heavily on specific features. Because of this, the network becomes more flexible and performs better on new images.
8. Early stopping helps prevent overfitting by stopping training once validation performance no longer improves. Even though an automatic callback was not used, the training graphs were monitored manually to identify the point where the model already achieved its best generalization performance.

**C. Performance Comparison**

9. The improved model showed better and more stable performance compared to the first model. Validation accuracy reached 100% faster, and the validation loss became much smaller, indicating stronger confidence in predictions. The training and validation results also became more balanced.
10. Among the improvements applied, Batch Normalization had the biggest impact. It allowed the model to train faster and stabilize early in the training process, which helped the model achieve high accuracy within only a few epochs.
11. Yes, the gap between training and validation accuracy became smaller after the improvements. Data augmentation and dropout helped make the model more robust, preventing it from memorizing only the training data and improving its performance on unseen samples.

**D. Explainability (Grad-CAM Integration)**

12. Grad-CAM helped explain how the model made predictions by highlighting the image regions that influenced the classification result. The heatmap showed that the model focused mainly on the chili itself, especially its shape, texture, and color patterns.
13. Yes, the improved model showed better attention to relevant image regions. Earlier versions sometimes focused on background areas, but the updated model concentrated more on the actual pepper. This suggests that the architectural improvements helped the model learn more meaningful visual features.
14. Explainability is important because it helps users understand how and why a model makes predictions. It increases trust in the system, especially in critical applications like healthcare or autonomous systems. It is also useful for detecting bias, identifying errors, and improving the overall reliability of the model.
