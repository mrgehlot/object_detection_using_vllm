# Vision Language Model Demo

![demo](./demo_image.png)

Point your webcam at something and a small vision language model, SmolVLM, tells you what it sees, in real time. The model runs on your own computer through llama.cpp, so the pictures go only to the server you choose.

**[Open the page](https://mrgehlot.github.io/object_detection_using_vllm/)** once your llama.cpp server is running (see the setup below).

## Features

- **Real-time Camera Feed**: Live video streaming with instant frame capture
- **AI-Powered Analysis**: Natural language understanding of visual content
- **Customizable Instructions**: Tailor AI prompts for specific use cases
- **Responsive Web Interface**: Modern, beautiful UI optimized for demos
- **Configurable Intervals**: Adjustable request frequency for different needs

## How to Setup

### Prerequisites

1. **Clone this repository**:
   ```bash
   git clone https://github.com/mrgehlot/object_detection_using_vllm.git
   cd object_detection_using_vllm
   ```

2. **Install llama.cpp**: Follow the [official installation guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md) to set up llama.cpp on your system

### Running the Demo

1. **Start the llama.cpp server** with SmolVLM model:
   ```bash
   llama-server -hf ggml-org/SmolVLM-500M-Instruct-GGUF
   ```
   
   <!-- INSERT START: API endpoint screenshot and note -->
   ![llama.cpp server output](./server_image.png)
   
   - After starting the server, **your API endpoint appears on the second last line** of the console output (as shown in the image above). Use that URL (e.g., `http://localhost:8080`) in the web app's API Endpoint field.
   <!-- INSERT END -->
   
   **GPU Acceleration** (optional):
   - For NVIDIA GPUs: Add `-ngl 99` flag
   - For AMD/Intel GPUs: Add `-ngl 99` flag
   
   **Alternative Models**: Explore other multimodal models in the [llama.cpp documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)

3. **Open the web interface**: In your code editor, right-click on the `index.html` file and copy the file path, then paste it into your browser's address bar

4. **Configure settings** (optional):
   - Modify the AI instruction prompt for specific use cases
   - Adjust the request interval based on your needs
   - Customize the API endpoint if needed (paste the URL shown by the server)

5. **Start detection**: Click "Start Detection" and watch the AI analyze your camera feed in real-time

## Customization

- **Instructions**: Modify the AI prompt to return specific formats (e.g., JSON responses)
- **Intervals**: Choose from 100ms to 2-second intervals between requests
- **API Endpoint**: Point to your local or remote llama.cpp server instance

## Technical Details

This demo showcases the power of Vision Language Models by combining:
- MediaDevices API for real-time camera access and video streaming
- Canvas API for frame capture and base64 encoding for AI processing
- llama.cpp server integration for multimodal AI inference
- Modern web technologies for a responsive user experience
