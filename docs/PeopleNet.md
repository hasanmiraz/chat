https://docs.nvidia.com/metropolis/TLT/tlt-user-guide/text/purpose_built_models/peoplenet.html
# Instructions to Run Inference
- Needs to be inside [[NVIDIA TAO Toolkit]]
- Guide to NGC CLI: https://docs.ngc.nvidia.com/cli/cmd.html

1. See a list of deployable PeopleNet models and choose one
```bash
ngc registry model list nvidia/tao/peoplenet:deployable_*
```

2. Download the model
```bash
ngc registry model download-version nvidia/tao/peoplenet:deployable_quantized_onnx_v2.6.3
```

3. Navigate to the model's folder and start the TAO container inside this directory
```bash
docker run --gpus all -it --rm \
  -v "$PWD":/workspace \
  nvcr.io/nvidia/tao/tao-toolkit:6.0.0-deploy \
  /bin/bash
```

4. create a minimal spec file
```bash
cat > peoplenet_infer.yaml <<'YAML'
inferencer_config:
  batch_size: 1
  image_width: 960
  image_height: 544
  image_channels: 3
  gpu_id: 0

postprocessor_config:
  confidence_threshold: 0.3
  nms_iou_threshold: 0.5
  top_k: 200

class_labels:
  - person
  - bag
  - face
YAML
```

5. Build the TensorRT engine version of the model
	- apparently, this optimises the model for inference for this specific GPU. It produces a binary file in the format `.engine`
	- the filenames below depend on exactly what filenames are inside your folder
	- use `/workspace/` to access files that are in the directory where the container was created
```bash
detectnet_v2 gen_trt_engine \
  -m /workspace/resnet34_peoplenet.onnx \
  -e /workspace/peoplenet_infer.yaml \
  --data_type fp16 --batch_size 1 \
  --engine_file /workspace/peoplenet_b1_fp16.engine \
  -r ./tao_runs/peoplenet_build
```

Current Error: 
```text
google.protobuf.text_format.ParseError: 1:1 : Message type "Experiment" has no field named "inferencer_config".
```
which is weird because in the YAML, we do have an `inferencer_config` field!
