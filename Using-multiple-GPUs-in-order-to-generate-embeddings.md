Multiple GPUs can be used in order to generate embeddings. Since the embeddings are generated using batches, those batches can be sent to different GPUs. If you have the resources, you will need to use some resource scheduler like [Slurm](https://slurm.schedmd.com/) and the python file `neural_document_aligner/generate_embeddings.py`.

When using `neural_document_aligner/generate_embeddings.py`, there are two options that are really interesting in order to use multiple GPUs in order to generate embeddings:

* `--max-groups N`: number of processes which will be generating embeddings (e.g. if you want to use 2 GPUs, this option must be set to 2).
* `--group N`: this option is like the process ID. This value has to be in the range `0 <= N < --max-groups`.

If you combine these options with a resource scheduler where each process allocate 1 GPU, you will be able to generate embeddings using multiple GPUs.

Once you have generated the embeddings, you can use them in the neural document aligner without the option `--generate-embeddings` since they have been already generated.