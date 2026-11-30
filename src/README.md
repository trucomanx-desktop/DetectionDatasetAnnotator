# detection-dataset-annotator

A slight annotator of detection datasets

![logo](https://raw.githubusercontent.com/trucomanx-desktop/DetectionDatasetAnnotator/main/screenshot.png)

## 1. Installing

To install the package from [PyPI](https://pypi.org/project/detection-dataset-annotator/), follow the instructions below:

### With pip

```bash
pip install --upgrade detection-dataset-annotator
```

Execute `which detection-dataset-annotator` to see where it was installed, probably in `/home/USERNAME/.local/bin/detection-dataset-annotator`.

### With pipx (recommended for desktop applications)

```bash
py -m pip install --user pipx
py -m pipx ensurepath
pipx install detection_dataset_annotator
```

If you need to upgrade later: `pipx upgrade detection_dataset_annotator`

### Using

To start the project generator, use the command below:

```bash
detection-dataset-project
```
And select an image `base` directory with a subdirectory 'images' (mandatory) 
```  
base/
    images/  
        image1.png  
        image2.png 
        ... 
```

To start the annotator, use the command below:

```bash
detection-dataset-annotator
```

## 2. More information

You can also use:

```bash
detection-dataset-labeler
```

If you want more information go to [doc](https://github.com/trucomanx-desktop/DetectionDatasetAnnotator/blob/main/doc) directory.

## 3. Buy me a coffee

If you find this tool useful and would like to support its development, you can buy me a coffee!  
Your donations help keep the project running and improve future updates.  

[☕ Buy me a coffee](https://ko-fi.com/trucomanx) 

## 4. License

This project is licensed under the GPL license. See the `LICENSE` file for more details.
