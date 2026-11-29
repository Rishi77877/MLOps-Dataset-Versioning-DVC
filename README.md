# Dataset Versioning Using DVC

This project demonstrates dataset versioning using Git and DVC.

## Execution Commands
python -m dvc init
python -m dvc add data/student.csv
python -m dvc checkout
python -m dvc push

## Results
- Version 1: Four student records.
- Version 2: Six student records.
- Previous dataset restored successfully.
- Both dataset versions pushed to local remote storage.
