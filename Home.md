Welcome to the DeepMimic wiki!

- To train DeepMimic

	``python eDeepMimic.py --arg_file file.txt``

- Use the ``--vis`` flag to visualize the agent during execution.

example

```bash
# Walking agent
python DeepMimic.py --arg_file args/run_humanoid3d_walk.txt --vis

# Backflip agent
python DeepMimic.py --arg_file args/run_humanoid3d_backflip.txt --vis

# Kicking agent
python DeepMimic.py --arg_file args/run_humanoid3d_kick.txt --vis
```