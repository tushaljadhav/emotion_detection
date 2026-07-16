"""
This module initiates the Flask application to run the Emotion Detection system.
It provides routes to render the web interface and process analysis requests.
"""

from flask import Flask, render_template, request
from EmotionDetection.emotion_detection import emotion_detector

app = Flask("Emotion Detector")

@app.route("/emotionDetector")
def detect_emotion():
    """
    Renders the analysis result of the input text using Watson NLP.
    If the text is invalid or empty, it returns an error message.
    """
    text_to_analyze = request.args.get('textToAnalyze', '')

    # Analyze the emotion of the input text
    result = emotion_detector(text_to_analyze)

    # Check for invalid or blank inputs
    if result['dominant_emotion'] is None:
        return "Invalid text! Please try again"

    # Format and return the output string
    return (
        f"For the given statement, the system response is "
        f"'anger': {result['anger']}, 'disgust': {result['disgust']}, "
        f"'fear': {result['fear']}, 'joy': {result['joy']} and "
        f"'sadness': {result['sadness']}. "
        f"The dominant emotion is {result['dominant_emotion']}."
    )

@app.route("/")
def render_index_page():
    """
    Renders the homepage/index.html web page.
    """
    return render_template("index.html")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
