Find all images on Docker Hub, search "[peng00](https://hub.docker.com/search/?q=peng00&type=image)"

Pull the relevant image
`docker pull peng00/[image-name]`

Run the image
```
docker run --runtime=nvidia -ti -p 5001:5001 peng00/[image-name]
```

# Testing
## object_detection
navigate to `models/research`. Test the installation of `object_detection` with:
```
python object_detection/builders/model_builder_test.py
```

You'll need to downlowad `cuDNN` if you get an error saying its missing (check if it is actually missing in `/usr/local/cuda-[version]/lib64` first, or that the aforementioned directory is not included in `LD_LIBRARY_PATH`)

Download cudnn [here](https://developer.nvidia.com/rdp/cudnn-download), need to register an account with NVIDIA. Because we're running it in docker and this file has restricted access, you'll need to download it on your local machine first, then use `docker cp` to paste it into your container. Refer to their official [installation guide](https://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html) to paste the missing `cuDNN` files into your `CUDA`'s `lib64` folder

**Note** if your downloaded cuDNN library has a `.solitairetheme8`, rename it to change `.solitairetheme8` to `.tgz`. For example:
```
mv cudnn-9.0-linux-x64-v7.5.0.56.solitairetheme8 cudnn-9.0-linux-x64-v7.5.0.56.tgz
```

## Gibson Drone Env
type `tmux` in console to start `tmux`

navigate to `/root/mount/gibson/ray-gibson/models/research/object_detection/` and
```
python drone-obj.py
```

`ctrl + b` then `c` to create a new `tmux` window
navigate to `/root/mount/gibson/gibson/utils/` and
```
python web_ui.py
```

You can now checkout the drone's view at `localhost:5001`

To test without the object_detection, navigate to `/root/mount/gibson/ray-gobson/train/` and
```
python drone-test.py
```
then run `web_ui.py` like before

# Comments
Right now the `my_drone_env` returns `rgb_filled` observations that have been passed through `object_detection`. It is not used in reward.

The `drone-obj.py` takes A WHILE to fire up as it has to first download the Model (download it locally in the future for faster speed). The time between each step also became awfully long with the object_detection, although the benchmark provided in the TensorFlow repo says it should be in the `ms` range. I'm also using a higher accuracy model since Gibson's images are of horrible resolution, this also effects the speed.

ToDo: train a that works with Gibson style image so we can still detect objects with less accurate but faster models.

Also a binary classifier would be way faster than a generic all purpose classifier.