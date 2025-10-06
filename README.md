# AIPI-590---XAI-Assignment-4
This repository is for Duke's AI MEng course, AIPI 590: Emerging Trends in Explainable Artificial Intelligence (XAI). This course is taught by [Dr. Brinnae Bent](https://runsdata.org) and launches in Fall 2024. 

In this repository, you will find example Colab notebooks covering the following topic:

# Explainable Deep Learning for Wildlife Conservation

A comprehensive implementation and analysis of GradCAM explainability techniques for wildlife species classification using deep learning.

## 🎯 Project Overview

This project applies four GradCAM variants (GradCAM, GradCAM++, ScoreCAM, and LayerCAM) to explain wildlife species identification using a pretrained ResNet-50 model. The goal is to understand what visual features deep learning models use to classify animals, supporting trustworthy AI deployment in conservation applications.

**Domain**: Wildlife Conservation - Endangered Species Monitoring  
**Model**: ResNet-50 (pretrained on ImageNet)  
**Framework**: PyTorch

## 🏆 Results Summary

- **Accuracy**: 5/5 species correctly identified (100%)
- **Species Analyzed**: Tiger, African Elephant, Giraffe, Lion, Giant Panda
- **Methods Compared**: 4 explainability techniques
- **Key Finding**: All methods successfully identified wildlife, but showed distinct attention patterns based on species morphology

## 📊 Key Findings

### Model Performance
All species were correctly classified with high confidence:
- Tiger: Conf 18.076
- Elephant: Conf 19.784
- Giraffe: Conf 12.953
- Lion: Conf 21.849
- Panda: Conf 16.444

### Attention Pattern Insights

**Sharpest Focus**: Lion (mane region) - concentration: 0.184  
**Most Distributed**: Panda (body markings) - concentration: 0.082  
**Highest Consensus**: Elephant - all methods produced nearly identical heatmaps  
**Greatest Variation**: Giraffe - methods differed in neck vs. body emphasis

### Method Comparison

| Method | Avg Sparsity | Avg Concentration | Best Use Case |
|--------|--------------|-------------------|---------------|
| GradCAM | 0.467 | 0.123 | Real-time general monitoring |
| GradCAM++ | 0.439 | 0.120 | Precise feature localization |
| ScoreCAM | 0.380 | 0.106 | High-stakes decisions |
| LayerCAM | 0.439 | 0.127 | Research & detailed analysis |

## 🚀 Getting Started

### Prerequisites
```bash
Python 3.8+
PyTorch 2.0+
CUDA (optional, for GPU acceleration)
```

## 🔬 Methodology

### GradCAM Variants Implemented

1. **GradCAM**: Baseline gradient-weighted class activation mapping
   - Uses global average pooling of gradients
   - Fast, single backward pass
   
2. **GradCAM++**: Improved pixel-wise weighting
   - Better for multiple objects
   - Enhanced localization accuracy

3. **ScoreCAM**: Gradient-free forward passing
   - More stable, less sensitive to noise
   - Computationally expensive but reliable

4. **LayerCAM**: Spatial resolution preservation
   - Sharpest boundaries
   - Best for fine-grained details

### Target Layer
All methods applied to ResNet-50's `layer4` (final convolutional block) for optimal feature extraction.

## 📈 Quantitative Analysis

### Metrics Used
- **Sparsity**: Proportion of pixels above 0.5 threshold (broader attention)
- **Concentration**: Proportion of pixels above 0.8 threshold (sharp focus)
- **Mean Activation**: Average attention intensity
- **Standard Deviation**: Attention variation

### Species-Specific Patterns

**Lion** (Highest Concentration: 0.184)
- Extremely focused on mane region
- All methods converge tightly
- Single dominant feature

**Panda** (Lowest Concentration: 0.082)
- Distributed across body markings
- Requires multiple visual cues
- No single dominant feature

## 🌍 Conservation Applications

### Why Explainability Matters

**Anti-Poaching Surveillance**
- Verify alerts focus on actual animals, not background
- Build ranger trust in automated systems
- Reduce false positive response rates

**Population Monitoring**
- Detect systematic biases (e.g., male vs. female focus)
- Validate ecological data accuracy
- Ensure equal detection across demographics

**Endangered Species Detection**
- Extra verification for rare sightings
- Human-in-the-loop validation
- Scientific publication requirements

## 🔍 Key Observations

### Appropriate Visual Cues Identified
- Tiger: Stripe patterns on face and body
- Elephant: Ears, trunk, and body mass
- Giraffe: Long neck and spot patterns
- Lion: Mane and facial features
- Panda: Black and white markings

### Surprising Findings
1. **Class Label Discovery**: Initial "Class 292" and "Class 352" were actually correct predictions with incomplete label dictionary
2. **Lion's Sharp Focus**: 2.2x higher concentration than panda suggests male-specific feature bias
3. **Method Convergence**: When model is confident, all methods agree strongly
4. **ScoreCAM Consistency**: Always most conservative across all species

## 🛠️ Technical Details

### Model Architecture
- **Base Model**: ResNet-50
- **Pretraining**: ImageNet (1000 classes)
- **Input Size**: 224x224 pixels
- **Normalization**: ImageNet mean/std

### Computational Requirements
- **RAM**: 8GB minimum, 16GB recommended
- **GPU**: Optional but recommended for ScoreCAM
- **Inference Time**: 
  - GradCAM: ~50ms per image
  - GradCAM++: ~60ms per image
  - ScoreCAM: ~500ms per image (GPU), ~2s (CPU)
  - LayerCAM: ~55ms per image

## 📚 Documentation

Detailed documentation available in `docs/`:
- **reflection.md**: Complete analysis and insights
- **method_comparison.md**: Technical comparison of GradCAM variants

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🙏 Acknowledgments

- ResNet-50 pretrained weights from PyTorch
- GradCAM implementation based on pytorch-grad-cam library
- Assignment framework from course on Explainable AI

## 📧 Contact

Project Link: https://github.com/yourusername/wildlife-gradcam-explainability


**Note**: some format helped by Claude 4.5 sonnet on 10/06/2025 8:07am.