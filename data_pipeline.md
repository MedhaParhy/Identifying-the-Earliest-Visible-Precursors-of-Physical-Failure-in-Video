1. First, use ffmpeg to slice videos into frames (jpegs)
2. Zip files and upload to cvat
3. Label in cvat and export annotations as CVAT video 1.1
4. Use annotation parser to parse annotations into csv (adjusts for cvat output in combining all videos and adjusts frames based on that)
