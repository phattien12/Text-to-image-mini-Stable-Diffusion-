<h1 align="center">🎨 Text-to-Image Generation (Mini Stable Diffusion)</h1>

<p align="center">
Generate high-quality images from text prompts using <b>Stable Diffusion</b> on Google Colab (GPU).
</p>

<hr>

<h2>📌 1. Overview</h2>

<p>
This project demonstrates a <b>text-to-image generation pipeline</b> using the <b>Stable Diffusion v1.5</b> model from Hugging Face Diffusers.
</p>

<p>
Given a natural language prompt, the model generates realistic or artistic images by leveraging <b>latent diffusion models</b>.
This allows efficient image synthesis without operating directly in pixel space.
</p>

<ul>
<li>🧠 Model: Stable Diffusion v1.5</li>
<li>⚡ Framework: HuggingFace Diffusers</li>
<li>🚀 Device: GPU (Colab T4)</li>
</ul>

<hr>

<h2>🧠 2. How It Works</h2>

<p>
Stable Diffusion works in 3 main stages:
</p>

<ol>
<li><b>Text Encoding:</b> Convert prompt into embeddings using a text encoder (CLIP)</li>
<li><b>Diffusion Process:</b> Iteratively denoise latent noise into structured representation</li>
<li><b>Decoding:</b> Convert latent representation into image using VAE</li>
</ol>

<pre>
Text Prompt → Text Encoder → Latent Noise → Diffusion → VAE Decoder → Image
</pre>

<hr>

<h2>⚙️ 3. Installation</h2>

<pre>
pip install diffusers transformers accelerate scipy safetensors
</pre>

<p>
These libraries provide model loading, GPU acceleration, and efficient inference.
</p>

<hr>

<h2>🔐 4. Authentication</h2>

<p>
Login to Hugging Face to access the model:
</p>

<pre>
from huggingface_hub import login
login()
</pre>

<p>
You need a valid Hugging Face token to download the model.
</p>

<hr>

<h2>📦 5. Load Model</h2>

<pre>
from diffusers import StableDiffusionPipeline
import torch

pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
)

pipe = pipe.to("cuda")
</pre>

<ul>
<li><b>FP16</b> reduces GPU memory usage</li>
<li><b>CUDA</b> accelerates inference</li>
</ul>

<hr>

<h2>🖼️ 6. Generate Image</h2>

<pre>
prompt = "a cute cat astronaut, high detail, 4k"
image = pipe(prompt).images[0]
image.save("output.png")
</pre>

<p>
The model generates an image based on the given prompt.
</p>

<hr>

<h2>⚡ 7. Memory Optimization</h2>

<pre>
pipe.enable_attention_slicing()
pipe.vae.enable_slicing()
</pre>

<ul>
<li>Reduces VRAM usage</li>
<li>Helps avoid Out-Of-Memory (OOM) errors</li>
</ul>

<hr>

<h2>🎛️ 8. Advanced Generation</h2>

<pre>
image = pipe(
    prompt="a futuristic city at sunset, cyberpunk style",
    num_inference_steps=30,
    guidance_scale=7.5
).images[0]
</pre>

<ul>
<li><b>num_inference_steps:</b> Higher → better quality, slower</li>
<li><b>guidance_scale:</b> Higher → closer to prompt</li>
</ul>

<hr>

<h2>🧪 9. Batch Generation</h2>

<pre>
prompts = ["a dog wearing sunglasses", "a robot painting"]

images = pipe(prompts).images
</pre>

<p>
Generates multiple images in one forward pass.
</p>

<hr>

<h2>🎯 10. Prompt Engineering</h2>

<pre>
image = pipe(
    prompt="a beautiful anime girl",
    negative_prompt="blurry, low quality, bad anatomy"
).images[0]
</pre>

<ul>
<li><b>Prompt:</b> what you want</li>
<li><b>Negative prompt:</b> what you want to avoid</li>
</ul>

<hr>

<h2>📊 11. Key Parameters</h2>

<table border="1" cellpadding="8" cellspacing="0">
<tr>
<th>Parameter</th>
<th>Description</th>
</tr>
<tr>
<td>prompt</td>
<td>Text description of image</td>
</tr>
<tr>
<td>num_inference_steps</td>
<td>Number of denoising steps</td>
</tr>
<tr>
<td>guidance_scale</td>
<td>Prompt adherence strength</td>
</tr>
<tr>
<td>negative_prompt</td>
<td>Undesired features</td>
</tr>
</table>

<hr>

<h2>📈 12. Performance</h2>

<ul>
<li>GPU: Colab T4</li>
<li>Time per image: ~5–10 seconds</li>
<li>Resolution: 512x512</li>
</ul>

<p>
Using FP16 and slicing significantly reduces memory usage while maintaining good image quality.
</p>

<hr>

<h2>🚨 13. Notes & Warnings</h2>

<ul>
<li>Model may generate biased or unrealistic outputs</li>
<li>Prompt quality heavily affects results</li>
<li>High steps → better quality but slower</li>
</ul>

<hr>

<h2>🚀 14. Future Improvements</h2>

<ul>
<li>Use Stable Diffusion XL (higher quality)</li>
<li>Add ControlNet for guided generation</li>
<li>Use LoRA for fine-tuning styles</li>
<li>Build web UI (Streamlit / Gradio)</li>
</ul>

<hr>

<h2>🛠️ 15. Tech Stack</h2>

<ul>
<li>Python</li>
<li>PyTorch</li>
<li>Diffusers (Hugging Face)</li>
<li>Transformers</li>
</ul>

<hr>

<h2>📌 16. Key Takeaways</h2>

<ul>
<li>Text-to-image models can generate high-quality images from simple prompts</li>
<li>Latent diffusion is efficient and scalable</li>
<li>Prompt engineering is critical for good results</li>
</ul>

<hr>

<h2>👨‍💻 Author</h2>

<p>
Phat – A passionate researcher in <b>Computer Vision</b>, <b>Artificial Intelligence</b>, and <b>Multimodal Image Processing</b>.
</p>

<p align="center">
🔥 Explore the power of generative AI with Stable Diffusion!
</p>