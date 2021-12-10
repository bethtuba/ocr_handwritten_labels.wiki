1. Download images and metadata.
   1. In a web browser, log into the [Fern Portal](https://pteridoportal.org/) 
       and download an occurrence file, which should contain human-created transcriptions 
       of the herbarium sheet text:
   1. As an authenticated user, click the "Crowdsource", and click the pencil icon 
      next to the desired dataset.
   1. Click the "Exporter" tab. Create a search query (e.g. 
      *Collector/Observer CONTAINS Steyermark*).
       1. For "Processing Status" select "Reviewed." (This ensures that you have ground truth
          data, i.e. transcribed by humans and reviewed by staff, to compare to the OCR.)
       1. For "Structure," select "Darwin Core."
       1. For "Data Extensions," deselect "include Determination History"
          and select "include Image Records."
       1. (Compression should already be checked, and "CSV" selected for file format.)
       1. For "Character Set" select "UTF-8 (unicode)."
       1. Click "Download Records" button.
   1. Place this downloaded ZIP file in your working directory.
1. **Download your image set**.
    1. Run the script `utilities\join_occurrence_file_with_image_urls.py`, pointing to 
       the ZIP file you just downloaded.  A new CSV file 
       (e.g. "occurrence_file_with_images.csv") is created in the same directory. 
    1. Run the script `utilities\download_images_from_csv.py`, pointing to (1) the
       "occurrence_file_with_images.csv" file, and (2) the desired directory for the 
       downloaded image set.
1. **Retrieve and save OCR data for your image set**.
    1. Run the script `gather_ocr_data_from_cloud_platforms.py` pointing to the folder of 
       images downloaded in the previous step, and the "occurrence_with_image_urls" file.
    1. (To cut down on cloud usage, the program attempts to find already existing
       ocr response objects, and any OCR responses generated will be saved in the 
       `ocr_responses` folder, with one subfolder for each cloud platform.)  For a brand-new
       set of images, this script will take 23-30 seconds per image.
    1. The file "occurrence_with_ocr-<yyyy_mm_dd-hh_mm_ss>.csv" will be saved in the folder
       `test_results`.
    1. To generate annotated images for each image and cloud platform, e.g. if you want
       to visualize and manually compare, add a flag 'True' to the script.
       These images are saved within a new subfolder called `cloud_ocr-[yyyy_mm_dd-hh_mm_ss]`.
       (e.g. `python gather_ocr_data_from_cloud_platforms.py images True`)
1. **Compare OCR data to ground truth data**.
    1. Run the script `prep_comparison_data.py` with the "occurrences_with_ocr" file
       generated in the previous step. This script saves 2 new files to the
       `test_results` folder:
        1. The occurrence file with 3 added columns,saved as 
           "occurrence_with_ocr_and_scores-<yyyy_mm_dd-hh-mm-ss>.csv":
            - `labelText` - ground truth data (compiled from the human-created transcriptions
              in the occurrence file) 
            - `awsMatchingScore` - The total "score" for the AWS Textract platform's OCR text
              found in this image. (Roughly, this score gives 1 pt for an exact match, 
              0.5 pt for a 60-99% match, and no points for any match <60%)
            - `gcvMatchingScore` - The total "score" for the GCV platform's OCR text
              found in this image.
        1. A file called "compare_word_by_word-<yyyy_mm_dd-hh_mm_ss>.csv" which shows
           the best OCR match (fuzzy match ratio) for each word in the ground truth text
           (taken from the occurrence file).
    1. (Note: because of the label-finding feature, this script takes roughly 23-30 seconds 
    per image on an average personal computer.)