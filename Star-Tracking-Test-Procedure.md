# Star Tracker Procedure

1. Capture pictures.  Initially, maximum side dimension of 512.  students can experiment with different resolutions to see how it affects the processing time and results.

2. Create a directory for the pictures on irvine-01.  On Irvine-01:

    >mkdir /data/capture
    
3. scp the pictures to the directory that was created.  On dev machine or gateway:  

    >scp *.jpg irvine-01:/data/capture

4. run /data/solve-field on the images.  On irvine-01:

    >cd /data/capture; /data/solve-field.sh *.img