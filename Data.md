# Data
SuperHuge provides a full data pipeline from loading raw or preprocessed EEG trials to applying transformations to each segments. It heavily rely on a predefined, structured metadata file and an organized EEG data storage. 

Fortunately, we have provided with you the scripts to process the most popular EEG AAD datasets, including KUL, DTU, and others, into the desired format. You can also customize the process pipeline for your own dataset.

We roughly split this module into three parts, the `metadata` part, the `dataset` part, and the `data interface` part.

## Metadata
Metadata, a.k.a. data to describe other data, are used to provide additional information to each EEG trials, such as its labels (such as the location of the attended speaker, or anything else), the path to load its stimuli (if available), subject ID, trial ID, and others. There are several core functionalities that rely on metadata, the `metadata filters` and the `cross validation`. Some transformations may also require some fields present in the metadata.

### Metadata Filters
To provide a maximized compatibility to all EEG datasets and all EEG tasks, we provide a functionality to filter out unwanted metadata items, and therefore unwanted EEG trials, subjects, and datasets with specified rules.

For example, some AAD datasets do not contain the original audio stimuli, nor the mel spectrogram. If someone wish to perform experiments to reconstruct the mel spectrogram (MFCC) from EEG responses, this person can apply a metadata filter to retain those metadata items that say, 'oh, this EEG trial is linked to a mel spectrogram'.

In another case, another person wish to apply a four-class directional focus decoding. This person would like to mark the four classes as 'left-front', 'left-rear', etc. But for some datasets, for example, our NJU AAD dataset, the attention label is based on azimuth. This person could apply a metadata filter to convert those azimuth-based EEG labels into the four class labels.

### Cross Validation
In recent years, conducting a proper cross-validation has become a key point to conclude convincingly. An inappropriate cross-validation experiment would lead to totally different results. For example, if someone conduct a within-trial cross-validation, this person would almost definitively get almost perfect results when this person want to determine the attended direction from EEG signals. Conducting a leave-one-out experiment is then become essential.

Based on this idea, this package is carried out with several predefined cross-validation functions: leave-one-trial/subject/dataset-out. Users are allowed to extend their own functionalities.

Users can easily switch between predefined and customized experiments using a yaml config file.

# Dataset
We have provided users with predefined, well-written Pytorch dataset to load EEG, stimuli, and metadata in the same time. For classification and regression, we have implemented different subclass for more specific functionalities.

