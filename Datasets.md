# Datasets Module

## MRI Segmentation 🫀

#### Constructor
```python
class datasets.irm_seg.IRM_SEG(self, images_dir, labels_dir, transform=None, target_transform=None)
```
[[source](https://github.com/MalondaClement/aorta_analysis/blob/main/datasets/irm_seg.py)]

#### Parameters
* __images_dir__ (`str`) - path to images directory (format `.nii.gz`)
* __labels_dir__ (`str`) - path to labels directory (format `.nii.gz`)
* __transforms__ (`torchvision.transforms`) - transformation that must be apply on images (e.g. `torchvision.transforms.ToTensor`)
* __target_transform__ -

##### Returns
* Return an instance of `datasets.irm_seg.IRM_SEG` for a specific split (train, test or val).

##### Return type

* `datasets.irm_seg.IRM_SEG` --> `torch.utils.data.Dataset`

### Methods

```python
__len__(self)
```
##### Returns
* Retruns the number of slices in the split

##### Return type
* `int`

```python
__getitem__(self, idx)
```
#### Parameters
* __idx__ (`int`) -

##### Returns
* Returns image and label of index `idx`. Used by `torch.utils.data.DataLoader`.

##### Return type
* `tuple`
