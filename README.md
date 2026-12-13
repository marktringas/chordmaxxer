# Chordmaxxer

<<<<<<< HEAD
This repository was made to train a neural network to recognize the 8 open chord on guitar. If you wish to retrain the model yourself you can follow these steps:
=======
https://medium.com/@jacobfarhy23/can-a-convolutional-neural-network-accurately-categorize-different-open-guitar-chords-ab0548f6aea9?sharedUserId=jacobfarhy23

This repository was made to train a neural network to recognize the 8 open chord on guitar. The current model found in src has a 98% accuracy. If you wish to retrain the model yourself you can follow these steps:
>>>>>>> 5067875edd566ee04424cbf85f383c78d01d993e

1. Generate Images - Run the code from top to bottom in wav-to-spectrogram.ipynb

2. Train Model - Run the code from top to bottom in model.ipynb

# Blog Figures

All blog figures are generated in model.ipynb

## Accuracy and Loss Graphs
![AccAndLoss](/figures/accuracy_loss.png)

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    # accuracy
    axes[0].plot(history.history['accuracy'], label='Train Accuracy')
    axes[0].plot(history.history['val_accuracy'], label='Val Accuracy')
    axes[0].legend()
    axes[0].set_xlabel('Epochs')
    axes[0].set_ylabel('Accuracy')
    axes[0].set_title('Training and Validation Accuracy')

    # loss
    axes[1].plot(history.history['loss'], label='Train Loss')
    axes[1].plot(history.history['val_loss'], label='Val Loss')
    axes[1].legend()
    axes[1].set_xlabel('Epochs')
    axes[1].set_ylabel('Loss')
    axes[1].set_title('Training and Validation Loss')

    plt.tight_layout()
    plt.show()

## Confusion Matrix
![Conf](/figures/confusion_mtrx.png)

    plt.figure(figsize=(12, 12))
    plt.imshow(conf_matrix, interpolation='nearest', cmap=plt.cm.Blues)
    plt.title('Confusion Matrix')
    plt.colorbar()

    tick_marks = np.arange(len(class_names))
    plt.xticks(tick_marks, class_names, rotation=90)
    plt.yticks(tick_marks, class_names)

    text_colors = [['black' if conf_matrix[i, j] < 0.5 else 'white' for j in range(len(class_names))] for i in range(len(class_names))]
    thresh = conf_matrix.max() / 2.

    for i, j in itertools.product(range(conf_matrix.shape[0]), range(conf_matrix.shape[1])):
        plt.text(j, i, f'{conf_matrix[i, j]:.2f}', horizontalalignment='center', color=text_colors[i][j])
        
    plt.ylabel('True label')
    plt.xlabel('Predicted label')
    plt.show()