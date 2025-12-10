# CNN Filter Visualization Tutorial

**Understanding What Convolutional Neural Networks Learn**

A comprehensive tutorial exploring how Convolutional Neural Networks (CNNs) learn hierarchical features through visualization of filters and activation maps.

## Overview

This tutorial demonstrates how to visualize and interpret what different layers of a CNN learn when processing images. By examining convolutional filters and feature maps, you'll gain insights into the "black box" nature of deep learning models.

## Key Features

- Build a CNN from scratch using TensorFlow/Keras
- Visualize convolutional filters at different layers
- Generate activation maps to see what the network "sees"
- Compare how different images activate the same filters
- Understand the hierarchical feature learning process

## What You'll Learn

1. **First Layer**: Detects basic features like edges and simple patterns
2. **Middle Layers**: Combines basic features into more complex shapes
3. **Deep Layers**: Recognizes high-level patterns specific to the task

## Repository Structure

```
machine-learning-tutorial/
├── notebooks/
│   └── cnn_filter_visualization.ipynb    # Main tutorial notebook
├── figures/                               # Generated visualizations
├── data/                                  # Dataset storage (auto-downloaded)
├── requirements.txt                       # Python dependencies
├── README.md                              # This file
├── LICENSE                                # MIT License
└── assignment.txt                         # Assignment description
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. Clone this repository:
```bash
git clone https://github.com/adebisiabosede/machine-learning-tutorial.git
cd machine-learning-tutorial
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Navigate to the notebooks directory:
```bash
cd notebooks
```

2. Launch Jupyter Notebook:
```bash
jupyter notebook
```

3. Open `cnn_filter_visualization.ipynb` and run the cells sequentially.

## Dataset

This tutorial uses the MNIST dataset (handwritten digits), which will be automatically downloaded when you run the notebook. The dataset is ideal for this tutorial because:

- Small size (fast training)
- Grayscale images (easier visualization)
- Well-understood patterns
- Perfect for demonstrating feature learning

## Key Visualizations

The notebook generates several types of visualizations:

1. **Filter Visualizations**: What patterns each convolutional filter is looking for
2. **Feature Maps**: How the network responds to specific input images
3. **Layer Progression**: How representations evolve through the network
4. **Activation Comparisons**: How different images activate the same filters

All figures are automatically saved to the `figures/` directory.

## Learning Outcomes

By completing this tutorial, you will:

- Understand how CNNs extract hierarchical features
- Learn to visualize and interpret CNN internals
- Gain insights into network architecture design
- Develop intuition for transfer learning
- Build practical skills in neural network visualization

## Customization Ideas

Want to extend this tutorial? Try:

1. **Different Datasets**: CIFAR-10 (color images), Fashion-MNIST
2. **Architecture Variations**: Deeper networks, different filter sizes
3. **Advanced Techniques**: Grad-CAM, t-SNE visualization
4. **Comparative Studies**: Compare different architectures

## References

1. Zeiler, M. D., & Fergus, R. (2014). Visualizing and Understanding Convolutional Networks. ECCV 2014.
2. Olah, C., et al. (2017). Feature Visualization. Distill.
3. LeCun, Y., et al. (1998). Gradient-based learning applied to document recognition. Proceedings of the IEEE.
4. Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press.

## Accessibility

This tutorial has been designed with accessibility in mind:

- **Color Vision**: Uses colorblind-friendly colormaps (viridis)
- **Screen Readers**: All figures include descriptive titles and labels
- **Code Comments**: Extensive documentation throughout
- **Clear Structure**: Logical progression with section headers

## Author

**Adebisi Abosede Racheal**

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- TensorFlow/Keras team for the excellent deep learning framework
- MNIST dataset creators (Yann LeCun et al.)
- The visualization techniques are inspired by research from Zeiler & Fergus and the Distill publication

## Contributing

While this is primarily an educational assignment, suggestions and improvements are welcome! Please feel free to:

- Open issues for bugs or unclear explanations
- Suggest additional visualizations or techniques
- Share your own extensions or variations

## Citation

If you use this tutorial in your work, please cite:

```
@misc{cnn_visualization_tutorial,
  author = {Adebisi Abosede Racheal},
  title = {CNN Filter Visualization Tutorial},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/adebisiabosede/machine-learning-tutorial}
}
```

---

**Note**: This tutorial was created as part of a machine learning course assignment at the University of Hertfordshire (December 2025).
