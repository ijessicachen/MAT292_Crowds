# MAT292\_Crowds
Code for A Mathematical Model for Student Flow Through a Bottleneck

This specifically analyzes the flow of students moving in and out of lecture hall [MC254](https://lsm.utoronto.ca/webapp/f?p=210:1::::::) using a modified social force model. 

The code is largely built using cromosim ([docs](https://www.cromosim.fr/), [GitHub](https://github.com/sylvain-faure/cromosim/tree/master)). Specifically their code for the [Social Force Model](https://www.cromosim.fr/example_micro.html#social-force-model), and their code for [building a domain](https://www.cromosim.fr/example_dom.html) (MC254 and the hallway outside of it).

## How to Run

Intall cromosim
```bash
pip install cromosim
```

Launch Command
```bash
python MC254_social.py --json input_MC254hall.json
```

For running simulations
- seeds 4, 11, and 30 in the json file are guaranteed to work with the current parameters
- other seeds may also work if the parameters are also adjusted.

## How it Works

`MC254_social.py` is the main file, it contains the loop that uses the social force model among other things.
- It processes `input_MC254hall.json` for information about the `groups`, `sensors`, and simulation paramaters. More information about the json file can be found in `input_MC254hall.md`.
- It imports the domain the simulation runs on from `MC254hall_domain.py`
- the `cromosim.domain` docs are altered to run our density-dependent model as can be seen in `domain_dd.py`
- the `cromosim.micro` docs are slightly altered to allow better visualization of velocities. More information can be found in `micro_edits.py`

More information on each these files can be found within them, they all have `KEY NOTES` about them listed at the top of the file (with the exception of the json file where the relevant comments can be found in `input_MC254hall.md`)
