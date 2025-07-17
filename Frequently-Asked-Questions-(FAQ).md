## 0. Verification test
- As an initial test to verify that Raidionics works properly on your computer, and before trying using your own data, the following should be performed.
1. Download the provided test data, available through the Raidionics GUI under `File > Download test data`, and extract the content.
2. Load the two MR scans (one contrast-enhanced T1-weighted and one FLAIR) inside Raidionics and run the preoperative segmentation task, selecting "Contrast-enhancing" as tumor type. A tutorial video for this use-case can viewed on [Youtube](https://youtu.be/WwMXF_wLgKI).  
3. Inspect the obtained segmentation masks if the processing succeeded. Otherwise please refer to the below list or visit the [issues](https://github.com/raidionics/Raidionics/issues) to find potential solutions.


## 1. The segmentation process finishes quickly and no segmentation is produced.
- The information available in the _Logs_ window might provide an explanation to an unsuccessful segmentation attempt, which can be found in the top menu-bar, under _Settings > Logs_ (alternatively using the `CTRL + L` shortcut).
- A purge of the models can be attempted to trigger a re-download. Simply open the _Settings_ panel (`CTRL + P` shortcut), in _System settings_ click the _Models purge_ option (with a trash bin icon).
- :warning: By default, the acquisition sequence for each MR scan is automatically identified using a classification model. In case of incorrect classification, make sure the proper MRI sequence type is filled in correctly for each MRI series in the right-hand panel. In addition, the setting for using manually-defined sequences should be enabled (top menu-bar, under _Settings > Preferences > Inputs/Outputs > Use manual MRI sequences_).

## 2. Models missing (manual download)
- :x: If the models are not being automatically downloaded when running Raidionics (e.g., internet/firewall issues), the segmentation and reporting tasks will not succeed.
- :bulb: All the models used by Raidionics can be manually downloaded at the following [Raidionics-models repo](https://github.com/raidionics/Raidionics-models/releases/tag/v1.3.0-rc). After downloading each model archive, you simply need to extract the content and place the obtained folder inside `~/.raidionics/resources/models/`.  
- :exclamation: Most tasks do require running multiple models, some as pre-processing steps. You can have a deeper look in the code where the executed pipelines are [created](https://github.com/raidionics/Raidionics/blob/master/utils/logic/PipelineCreationHandler.py), to download by hand the necessary models marked as _download_model(model_name='MRI\_Name')_

## 3. The software crashes when clicking on run segmentation or run reporting.
- If you are running Raidionics on macOS, make sure you have installed the proper version of the software. The installer with a name trailing _macOS.pkg_ will run on mac computers with Intel processors, while the installer with a name trailing _macOS-14-15_arm64.pkg_ is meant to be used on mac computers with an ARM processor (M1/M2/M3 series). :warning: There is a specific installer (name trailing _macOS-13_arm64.pkg_) for the first generation of macOS with M1 chip (running macos-13).