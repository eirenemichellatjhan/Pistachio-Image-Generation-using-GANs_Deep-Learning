# Pistachio-Image-Generation-using-GANs_Deep-Learning

This project explored generative modeling using pistachio images to synthesize realistic samples through adversarial learning. The goal was to train models capable of producing high-quality pistachio images that closely resemble real ones, evaluated using quantitative and perceptual metrics.

**Tools**: Python, TensorFlow, Keras, Matplotlib, NumPy

**Approach**: Compared three models: a simple GAN (baseline), a DCGAN with convolutional layers, and a fine-tuned DCGAN with adjusted filters, dropout, and learning rates for better balance between generator and discriminator.

**Results**: The Fine-Tuned DCGAN achieved the lowest FID score (181.93) on the full dataset, indicating the highest realism. It produced smoother and more visually coherent images compared to the Baseline and DCGAN models.

**Key Insight**: Fine-tuning hyperparameters such as filter size and learning rate significantly improved visual realism, even when training stability appeared lower.
