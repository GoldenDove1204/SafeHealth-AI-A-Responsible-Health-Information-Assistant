# SafeHealth-AI-A-Responsible-Health-Information-Assistant
A responsible AI-powered health education assistant that explains medical topics, summarizes health information, and promotes wellness awareness without offering diagnosis or treatment.
import gradio as gr
from transformers import pipeline

# Load model
model = pipeline(
    "text2text-generation",
    model="google/flan-t5-base",
    max_length=256
)

DISCLAIMER = (
    "⚠️ Medical Disclaimer: This information is for educational purposes only "
    "and does not replace professional medical advice. "
    "Please consult a qualified healthcare provider.\n\n"
)

def safehealth_ai(task, text):
    if len(text.strip()) < 10:
        return "Please provide more detailed health-related text."

    risky_keywords = ["diagnose", "prescribe", "dosage", "medicine", "treatment", "cure"]
    if any(word in text.lower() for word in risky_keywords):
        return (
            "I can't help with diagnosis or treatment. "
            "Please consult a licensed healthcare professional."
        )

    if task == "Explain a Health Topic":
        prompt = f"Explain the following health topic in simple, general, educational terms:\n{text}"
    elif task == "Summarize Health Article":
        prompt = f"Summarize the following health information for general understanding:\n{text}"
    elif task == "Understand Medical Terms":
        prompt = f"Explain these medical terms in plain language:\n{text}"
    elif task == "Prevention & Wellness":
        prompt = f"Provide general wellness and prevention information (no medical advice):\n{text}"
    else:
        return "Invalid task."

    response = model(prompt)[0]["generated_text"]
    return DISCLAIMER + response

interface = gr.Interface(
    fn=safehealth_ai,
    inputs=[
        gr.Dropdown(
            [
                "Explain a Health Topic",
                "Summarize Health Article",
                "Understand Medical Terms",
                "Prevention & Wellness"
            ],
            label="Choose Task"
        ),
        gr.Textbox(lines=6, placeholder="Enter health-related text here...")
    ],
    outputs=gr.Textbox(label="SafeHealth AI Response"),
    title="SafeHealth AI 🩺",
    description="A responsible AI assistant for general health education and awareness."
)

interface.launch()
