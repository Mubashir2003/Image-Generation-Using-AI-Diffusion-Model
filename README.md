🖼️ AI Image Generation Using Diffusion Model

This project leverages the Stable Diffusion v1.5 model to generate high-quality, AI-generated images based on user input prompts. It uses Hugging Face’s diffusers library and allows for customizable prompt input with GPU support.

📌 Features

Generate images from text prompts using Stable Diffusion.

Optional negative prompt to reduce unwanted outputs (e.g., blur, artifacts, watermarks).

Automatically detects and utilizes available GPU (CUDA or Apple MPS).

Saves the final image as generated_image.png.

🛠️ Requirements

Before running the code, make sure the following Python libraries are installed:

pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install diffusers transformers accelerate


⚠️ Adjust the PyTorch installation command depending on your system's CUDA version. For Apple M1/M2 chips, use torch with MPS backend.

🧪 Libraries Used
Library	Purpose
torch	Tensor operations and GPU acceleration
diffusers	For loading and running diffusion models like Stable Diffusion
transformers	Required for tokenizer/model configs
accelerate	Helps optimize inference on different hardware (CPU/GPU)
🚀 How to Run

Clone the repo or open in Google Colab
You can run this notebook directly in Google Colab or your local Python environment.

Run the script
When prompted, enter a descriptive prompt for the image you want to generate.

Output
The image will be generated and saved as generated_image.png in the working directory.

🖥️ Hardware Support

The script automatically detects and uses the best available hardware:

CUDA (NVIDIA GPU)

MPS (Apple Silicon)

CPU (Fallback if no GPU is available)

🧠 Model Details

Model: runwayml/stable-diffusion-v1-5

Scheduler: EulerAncestralDiscreteScheduler

Inference Steps: 30

Guidance Scale: 7.5

Image Size: 512 x 512 px

🔒 License

This project uses pre-trained models under the CreativeML Open RAIL-M license provided by RunwayML
.

🙋‍♂️ Example Prompt
Enter a prompt to generate an image: A futuristic city at night, neon lights, flying cars


Output:
An AI-generated image based on your description is saved as generated_image.png.
