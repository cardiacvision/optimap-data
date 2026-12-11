# optimap-data

Example datasets and tutorial assets for [`optimap`](https://github.com/cardiacvision/optimap), an open-source Python library for processing cardiac optical mapping and fluorescence imaging data.

Data files are hosted as [GitHub Release assets](https://github.com/cardiacvision/optimap-data/releases) rather than committed to Git.

## Usage

Files are downloaded automatically by `optimap`:

```python
import optimap as om

filepath = om.download_example_data("VF_Rabbit_1.npy")
video = om.load_video(filepath)
```

See the [Example Data Files](https://cardiacvision.github.io/optimap/main/tutorials/example_files/) page and [Tutorials](https://cardiacvision.github.io/optimap/main/tutorials/) for descriptions of the available datasets.

## Citation

If you use these example datasets in a publication, please cite [`optimap`](https://github.com/cardiacvision/optimap).
