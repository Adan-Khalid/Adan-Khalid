[All fields](../README.md)

# Satellites and 6G

The same radar ideas at two other scales: from 700 km up, and inside a phone network.

<img src="folder.webp" width="100%" alt="Open folder, Satellites and 6G, 1 public project and 1 in progress: satellite radar images of Sindh in May and August 2022 with water marked in blue, a close view of a shoreline, a simulated data frame, and the same frame used as radar">

| Side | What I did | Result |
| --- | --- | --- |
| **Flood maps** | Water found in Sentinel-1 radar images, which see through cloud. A pretrained satellite model, fine-tuned on 11 other floods, tested on the 2022 flood in Sindh, Pakistan, against outlines drawn by experts | Overlap with the experts (IoU) **0.708**; tuned brightness threshold 0.669. For the flood alone, maps published by TU Wien do better: 0.769 against 0.715. [Code](https://github.com/Adan-Khalid/sar-flood-mapping) |
| **Phone signals as radar** | The frame that carries data to a phone also measures the range, speed and direction of what it hits. Simulation, with one range check on public 28 GHz measurements | In progress, code not public yet. |

In the flood pictures, blue is water found by my network. It is not an official flood map. Contains modified Copernicus Sentinel data 2022.
