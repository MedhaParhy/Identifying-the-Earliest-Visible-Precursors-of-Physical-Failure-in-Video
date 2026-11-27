1. First, use ffmpeg to slice videos into frames (jpegs)

   for %f in (Dataset2\*.mp4) do mkdir "frames\%~nf" 2>nul & ffmpeg -i "%f" -q:v 2 "frames\%~nf\%~nf_%04d.jpg"
3. Zip files and upload to cvat

   for /d %d in (frames\*) do tar -a -c -f "%d.zip" -C frames "%~nxd"
5. Label in cvat and export annotations as CVAT video 1.1
6. Use annotation parser to parse annotations into csv (adjusts for cvat output in combining all videos and adjusts frames based on that)
