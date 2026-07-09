# highd-lane-change-extractor

A lightweight Python tool for extracting lane-change events and trajectory windows from the [highD dataset](https://levelxdata.com/highd-dataset/).

The highD dataset contains naturalistic vehicle trajectories recorded by drones on German highways. It is widely used in research on automated driving, traffic behavior analysis, trajectory prediction, lane-change prediction, and driver behavior modeling.

Preparing lane-change samples from the raw highD files can be repetitive. This repository provides a clean and reusable preprocessing pipeline for detecting lane-change maneuvers, extracting fixed time windows around each event, and saving the processed data in a machine-learning-friendly format.

---

## Why this repository?

The highD dataset already provides rich vehicle trajectory data, but many researchers still need to write their own preprocessing scripts before they can start modeling.

Common preprocessing tasks include:

* reading `tracks.csv`, `tracksMeta.csv`, and `recordingMeta.csv`
* detecting when a vehicle changes lane
* finding the frame where the lane change occurs
* extracting a time window before and after the maneuver
* labeling the maneuver as left lane change, right lane change, or lane keeping
* keeping useful features such as velocity, acceleration, lane ID, THW, DHW, TTC, preceding vehicle ID, and following vehicle ID
* saving the final samples for machine learning models

This repository is designed to make that process simple, transparent, and reusable.

---

## Main idea

The tool detects lane changes by checking changes in the `laneId` value of each vehicle trajectory.

For each vehicle ID, the trajectory is sorted by frame number. If the lane ID changes from one frame to another, the tool marks that point as a lane-change event. Around this event, a fixed time window is extracted.

For example, with the default highD frame rate of 25 Hz:

* 1 second before the lane change = 25 frames
* 1 second after the lane change = 25 frames
* total extracted window = 51 frames if the event frame is included

The extracted sample can then be used for lane-change intention prediction, trajectory prediction, driver behavior recognition, or other traffic-agent modeling tasks.

---

## Features

* Detect lane-change events from highD trajectory files
* Extract fixed-length windows before and after each lane-change event
* Support configurable window size in seconds or frames
* Label samples as:

  * `left_lane_change`
  * `right_lane_change`
  * `lane_keeping`
* Save extracted samples as `.csv` or `.pkl`
* Keep vehicle kinematic features:

  * position
  * velocity
  * acceleration
  * lane ID
  * vehicle class
  * driving direction
* Keep interaction-related features when available:

  * preceding vehicle ID
  * following vehicle ID
  * THW
  * DHW
  * TTC
* Support processing one recording or all 60 recordings
* Provide optional visualization for checking extracted maneuvers
* Designed for machine learning preprocessing pipelines

---

## Dataset

This repository is built for the highD dataset.

The highD dataset contains drone-based vehicle trajectories recorded on German highways. It includes:

* 60 recordings
* more than 110,500 vehicles
* six recording locations
* vehicle trajectories recorded at 25 Hz
* cars and trucks
* lane-level trajectory information
* surrounding vehicle information
* traffic metrics such as THW, TTC, and DHW

The dataset itself is not included in this repository.

You need to request and download the dataset from the official highD website:

```text
https://levelxdata.com/highd-dataset/
```

---

## Expected highD file structure

Each highD recording usually contains files like:

```text
01_tracks.csv
01_tracksMeta.csv
01_recordingMeta.csv
01_highway.jpg

02_tracks.csv
02_tracksMeta.csv
02_recordingMeta.csv
02_highway.jpg

...
```

A recommended folder structure is:

```text
highd-lane-change-extractor/
│
├── data/
│   └── highD/
│       ├── 01_tracks.csv
│       ├── 01_tracksMeta.csv
│       ├── 01_recordingMeta.csv
│       ├── 01_highway.jpg
│       ├── 02_tracks.csv
│       ├── 02_tracksMeta.csv
│       ├── 02_recordingMeta.csv
│       └── ...
│
├── outputs/
│   ├── lane_change_events.csv
│   ├── lane_change_windows.pkl
│   └── figures/
│
├── src/
│   ├── extractor.py
│   ├── visualization.py
│   └── utils.py
│
├── examples/
│   └── extract_recording_01.py
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/highd-lane-change-extractor.git
cd highd-lane-change-extractor
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

On Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Requirements

A minimal `requirements.txt` can include:

```text
numpy
pandas
matplotlib
tqdm
scikit-learn
```

Optional packages:

```text
seaborn
pyyaml
```

---

## Basic usage

Example: extract lane-change events from one highD recording.

```python
from src.extractor import HighDLaneChangeExtractor

extractor = HighDLaneChangeExtractor(
    tracks_path="data/highD/01_tracks.csv",
    tracks_meta_path="data/highD/01_tracksMeta.csv",
    recording_meta_path="data/highD/01_recordingMeta.csv",
    window_before_sec=1.0,
    window_after_sec=1.0
)

events, windows = extractor.extract()

events.to_csv("outputs/recording_01_lane_change_events.csv", index=False)
windows.to_pickle("outputs/recording_01_lane_change_windows.pkl")
```

---

## Example command-line usage

If you add a command-line interface, the tool can be used like this:

```bash
python src/extractor.py \
    --tracks data/highD/01_tracks.csv \
    --tracks-meta data/highD/01_tracksMeta.csv \
    --recording-meta data/highD/01_recordingMeta.csv \
    --window-before 1.0 \
    --window-after 1.0 \
    --output-dir outputs/
```

For all recordings:

```bash
python src/extractor.py \
    --data-dir data/highD/ \
    --all-recordings \
    --window-before 1.0 \
    --window-after 1.0 \
    --output-dir outputs/
```

---

## Extraction logic

The extraction process follows these steps:

1. Load the highD `tracks.csv` file.
2. Load metadata from `tracksMeta.csv` and `recordingMeta.csv`.
3. Sort each vehicle trajectory by frame.
4. For each vehicle ID, check the sequence of `laneId` values.
5. Detect lane changes where `laneId` changes between consecutive frames.
6. Mark the lane-change frame.
7. Extract a fixed time window before and after the lane-change frame.
8. Remove incomplete windows if the vehicle does not have enough frames before or after the event.
9. Assign a lane-change label.
10. Save event-level and trajectory-window-level outputs.

---

## Lane-change frame definition

By default, the lane-change frame is defined as:

```text
the first frame where the new laneId appears
```

For example:

```text
frame:   100 101 102 103 104 105
laneId:    2   2   2   3   3   3
```

The lane-change frame is:

```text
103
```

because this is the first frame where the vehicle appears in the new lane.

This definition is simple and reproducible. Users who need a different definition, such as the midpoint of the lateral transition, can modify the event-frame detection function.

---

## Left and right lane-change labels

The raw lane ID transition can be detected directly:

```text
old_lane_id -> new_lane_id
```

For example:

```text
2 -> 3
```

or:

```text
3 -> 2
```

The interpretation as left or right depends on the lane numbering and driving direction in the highD recording.

For this reason, the repository should not blindly assume that increasing lane ID always means left or right. A safer approach is to provide two modes:

### 1. Simple lane-ID mode

This mode labels the maneuver based only on the lane ID change:

```text
lane_id_increase
lane_id_decrease
```

### 2. Direction-aware mode

This mode uses recording metadata and lane geometry to map the lane ID transition to:

```text
left_lane_change
right_lane_change
```

This is the recommended mode when the final labels are used for research results.

---

## Output files

The tool produces two main output types.

### 1. Event-level file

This file contains one row per detected lane-change event.

Example:

```text
recording_id
vehicle_id
lane_change_frame
lane_change_time
old_lane_id
new_lane_id
lane_change_type
window_start_frame
window_end_frame
num_frames
driving_direction
vehicle_class
```

Example output:

```csv
recording_id,vehicle_id,lane_change_frame,lane_change_time,old_lane_id,new_lane_id,lane_change_type
1,245,1834,73.36,2,3,lane_id_increase
1,381,2541,101.64,4,3,lane_id_decrease
```

---

### 2. Window-level file

This file contains the full trajectory window around each event.

Example columns:

```text
recording_id
vehicle_id
event_id
frame
relative_frame
relative_time
x
y
xVelocity
yVelocity
xAcceleration
yAcceleration
laneId
precedingId
followingId
thw
dhw
ttc
label
```

Example:

```csv
recording_id,vehicle_id,event_id,frame,relative_time,x,y,xVelocity,yVelocity,laneId,label
1,245,1,1809,-1.00,124.3,6.1,31.2,0.05,2,left_lane_change
1,245,1,1810,-0.96,125.5,6.1,31.1,0.06,2,left_lane_change
```

---

## Lane-keeping samples

The repository can also extract lane-keeping samples.

Lane-keeping samples are useful for classification tasks where the model must distinguish between:

```text
left_lane_change
right_lane_change
lane_keeping
```

A lane-keeping sample is extracted from a vehicle trajectory where the lane ID remains constant during the selected window.

To avoid overlap with lane-change events, the tool should remove lane-keeping windows that are too close to any detected lane change.

Recommended rule:

```text
A lane-keeping sample should not overlap with a lane-change window from the same vehicle.
```

---

## Recommended default settings

For lane-change intention prediction:

```text
window_before_sec = 3.0
window_after_sec = 0.0
```

This uses only the past trajectory before the lane-change event.

For lane-change maneuver analysis:

```text
window_before_sec = 1.0
window_after_sec = 1.0
```

This captures the vehicle behavior before and after the lane change.

For sequence models such as LSTM, GRU, or Transformer:

```text
sampling_rate = 25 Hz
sequence_length = fixed window length
features = xVelocity, yVelocity, xAcceleration, yAcceleration, laneId, thw, dhw
```

---

## Possible machine learning tasks

The extracted data can be used for several research tasks.

### Lane-change intention prediction

Predict whether a vehicle will change lane using only the trajectory before the lane-change event.

Possible labels:

```text
left_lane_change
right_lane_change
lane_keeping
```

### Lane-change maneuver classification

Classify the full maneuver using trajectory information before and after the lane change.

### Motion prediction

Use the extracted window as input for predicting the future trajectory of the target vehicle.

### Driver behavior recognition

Analyze aggressive, normal, or defensive behavior around lane-change events.

### Interaction-aware prediction

Use surrounding vehicle information such as preceding and following vehicles to model the traffic context.

---

## Visualization

The repository can include simple plots for checking the extracted events.

Recommended plots:

* vehicle trajectory in the road coordinate system
* lane ID over time
* lateral position over time
* longitudinal velocity over time
* lateral velocity over time
* acceleration over time
* lane-change frame marked with a vertical line

Example:

```python
from src.visualization import plot_lane_change_event

plot_lane_change_event(
    window_data=windows[0],
    save_path="outputs/figures/event_001.png"
)
```

---

## Example figure content

A useful lane-change figure can include:

```text
x-position vs y-position
laneId vs time
xVelocity vs time
yVelocity vs time
xAcceleration vs time
yAcceleration vs time
```

The lane-change frame should be marked clearly.

---

## Important notes

### The highD dataset is not included

This repository does not redistribute the highD dataset. Users must download it from the official provider and follow the dataset license terms.

### Lane-change direction needs care

The lane ID transition is easy to detect, but the physical direction of the lane change depends on road direction and lane numbering. For accurate left/right labels, use direction-aware mapping.

### Event frame definition may vary

Different papers may define the lane-change event frame differently. This repository uses the first frame where the new lane ID appears by default. Users can modify this depending on their research question.

### Incomplete windows are removed

If a vehicle does not have enough frames before or after the detected event, the sample is removed by default. This avoids variable-length windows unless the user explicitly allows padding.

---

## Suggested configuration file

A configuration file can make experiments easier to reproduce.

Example `config.yaml`:

```yaml
data_dir: "data/highD"
output_dir: "outputs"

window_before_sec: 1.0
window_after_sec: 1.0

extract_lane_keeping: true
lane_keeping_ratio: 1.0

save_csv: true
save_pickle: true

drop_incomplete_windows: true

features:
  - x
  - y
  - xVelocity
  - yVelocity
  - xAcceleration
  - yAcceleration
  - laneId
  - precedingId
  - followingId
  - thw
  - dhw
  - ttc
```

---

## Suggested repository structure

```text
src/
├── extractor.py
├── visualization.py
├── utils.py
└── config.py

examples/
├── extract_single_recording.py
├── extract_all_recordings.py
└── visualize_event.py

outputs/
├── events/
├── windows/
└── figures/

tests/
└── test_extractor.py
```

---

## Citation

If you use the highD dataset, please cite the original highD paper:

```bibtex
@inproceedings{Krajewski2018highD,
  title={The highD Dataset: A Drone Dataset of Naturalistic Vehicle Trajectories on German Highways for Validation of Highly Automated Driving Systems},
  author={Krajewski, Robert and Bock, Julian and Kloeker, Laurent and Eckstein, Lutz},
  booktitle={2018 21st International Conference on Intelligent Transportation Systems (ITSC)},
  year={2018},
  pages={2118--2125},
  doi={10.1109/ITSC.2018.8569552}
}
```

If you use this repository, you can cite it as:

```bibtex
@software{highd_lane_change_extractor,
  title={highd-lane-change-extractor: A Python Tool for Extracting Lane-Change Events from the highD Dataset},
  author={Your Name},
  year={2026},
  url={https://github.com/YOUR_USERNAME/highd-lane-change-extractor}
}
```

---

## Roadmap

Planned features:

* [ ] Extract lane-change events from one recording
* [ ] Extract lane-change events from all recordings
* [ ] Save event-level CSV files
* [ ] Save trajectory-window pickle files
* [ ] Add lane-keeping sample extraction
* [ ] Add visualization tools
* [ ] Add direction-aware left/right lane-change mapping
* [ ] Add example notebooks
* [ ] Add baseline LSTM model for lane-change intention prediction
* [ ] Add baseline Transformer model
* [ ] Add unit tests

---

## License

This repository is released under the MIT License.

The highD dataset has its own license and usage conditions. Please check the official highD website before using or redistributing any data.

---

## Acknowledgment

This repository is built for researchers working with the highD dataset. The highD dataset was created by researchers at RWTH Aachen University and provides an important resource for automated driving, traffic behavior analysis, and trajectory prediction research.

---

## Keywords

```text
highD dataset
lane change
lane-change extraction
trajectory prediction
motion prediction
driver behavior
autonomous driving
automated vehicles
ADAS
traffic agents
vehicle trajectory
Python
machine learning
LSTM
Transformer
```
