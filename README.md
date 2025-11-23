# What is it?
Part of the automatic PJM translator project. A Python-based data pipeline that processes sign language video dataset by segmenting full-length videos into individual sign utterances with aligned captions. The pipeline takes videos with WebVTT subtitle files and produces a dataset of video-caption pairs suitable for machine learning applications.

# Techical stack
- FFMPEG for video processing and segmentation
- WebVTT parsing for caption alignment
- WebDataset for efficient ML dataset packaging
- HuggingFace Hub for dataset hosting
- Pandas for CSV data handling