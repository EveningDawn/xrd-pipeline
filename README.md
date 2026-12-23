Integrated Ring Detection, Solid Identification and Experiment Status
Final version, 11-16-2026
=====================================================================

Notebook:  Integrated_ring_solid_experiment_11-16-2026_final.ipynb

WHAT IS NEW IN THIS VERSION
---------------------------
  - Channels C + D by default (best accuracy on both datasets).
  - 16 worker processes instead of 24 threads.
  - Faster ring detection: the slow full-image steps now work only on the
    pixels that matter. Rings, labels and accuracy are identical to the
    previous version with the same channels.
  - Optional onset backtracking for new solids (off by default, see below).


REQUIREMENTS
------------
Python 3 with: numpy, scipy, pandas, scikit-image, tifffile, pillow,
openpyxl, psutil, tqdm (optional, for progress bars).

  pip install numpy scipy pandas scikit-image tifffile pillow openpyxl psutil tqdm


FOLDER LAYOUT
-------------
Paths are relative to the folder that holds the notebook:

    project/
  
      Integrated_ring_solid_experiment_11-16-2026_final.ipynb
      
      rawdata/                    raw dataset frames (.tif), 4000 frames
      
      validation_dataset/         validation dataset frames (.tif), 3000 frames
      
      rawdata_sequence.xlsx       ground truth for the raw dataset
      
      validation_sequence.xlsx    ground truth for the validation dataset
    

QUICK START
-----------
1. In the Config cell, choose the dataset:

       dataset = 'V'     validation dataset
   
       dataset = 'R'     raw dataset
   
2. Run the cells in order: Setup, Config, Library, solid identification
   library, Initialize, Run.
   
   After changing any setting, run the cells again from Config.
   
   (The worker processes copy the Setup, Config and Library cells as last
   run, into Results/<dataset>/_worker/_ring_worker.py.)

The results are written to:

   - Results/validation/Integrated_ring_solid_experiment_11-16-2026_final_result.txt
   - Results/rawdata/Integrated_ring_solid_experiment_11-16-2026_final_result.txt


CHANGING PATHS
--------------
All paths are in the Config cell, inside the 'R' and 'V' branches:

     INPUT_FOLDER         folder with the image frames
     
     OUTPUT_BASE_FOLDER   folder for results
     
     OUTPUT_FILE          the .txt result file
     
     GROUND_TRUTH_FILE    ground-truth .xlsx; set to '' to skip the accuracy table
   
Absolute paths also work, e.g. INPUT_FOLDER = r"F:\ADPT\validation_dataset/".


BEAM CENTER
-----------
CALIBRATION_CENTER in each branch of the Config cell:
  
     Raw dataset         given (700.5, 812.91)
     
     Validation dataset  given (761.88, 769.05)
   
Set CALIBRATION_CENTER = None to calculate the center from the data
(sharpness method, CENTER_SAMPLE_FRAMES = 40 frames). This adds a few seconds.


OUTPUT (.txt)
-------------
  - Prediction table: frame ranges, predicted label, ground-truth label, match (yes/no)
  - Prediction accuracy (frame level)
  - Experiment status and reason:
       SUCCESS   at least one fully liquid frame (material melted)
       ANOMALY   no liquid, and a solid spans the first to the last frame
       FAIL      no liquid, and no solid spans the whole dataset
  - Beam center used (given or calculated)
  - Start time, end time, total run time


EXPECTED RESULTS (channels CD, given center)
--------------------------------------------
       Dataset      Accuracy   Status    Run time*
       
       Validation   98.00%     SUCCESS   40.7 s
       
       Raw          99.98%     SUCCESS   55.0 s
   

KEY SETTINGS (Config cell)
--------------------------
     ENABLE_CHANNEL_A            A: global radial-profile peaks       (False)
     
     ENABLE_BLOB_CHANNEL         C: blob clusters                     (True)
     
     ENABLE_SINGLE_BLOB_CHANNEL  D: single significant blob           (True)
     
     ENABLE_ELONGATED_CHANNEL    E: elongated streak                  (False)
     
     N_WORKERS                   number of workers (16)
     
     USE_PROCESSES               True = worker processes, False = threads
     
     ENABLE_OVERLAY              True saves a ring-overlay PNG per frame (slower)
     
     HOMOGENEITY_THRESHOLD       GLCM value below which a frame is liquid (0.80)
     
     FRAME_START, FRAME_END      restrict the run to a frame range (None = all)
   
The diffuse sampling band and the halo exclusion band are not preset; both
are derived from the liquid frames of each run.

ONSET BACKTRACKING (optional, off by default)
