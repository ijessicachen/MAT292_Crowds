# MAT292\_Crowds
Code for A Mathematical Model for Student Flow Through a Bottleneck

This specifically analyzes the flow of students moving in and out of lecture hall [MC254](https://lsm.utoronto.ca/webapp/f?p=210:1::::::) using a modified social force model. 

The code is largely built using cromosim ([docs](https://www.cromosim.fr/), [GitHub](https://github.com/sylvain-faure/cromosim/tree/master)). Specifically their code for the [Social Force Model](https://www.cromosim.fr/example_micro.html#social-force-model), and their code for [building a domain](https://www.cromosim.fr/example_dom.html) (MC254 and the hallway outside of it).

## How to Run

The results from the report can be replicated by 

## How it Works
`MC254_social.py` is the main file
- It processes `input_MC254hall.json` for information about the students (`groups`), `sensors`, and simulation paramaters. More information about the json file can be found in the [cromosim micro doce](https://www.cromosim.fr/example_micro.html#social-force-model), and in `input_MC254hall.md`.
- It imports the domain the simulation runs on from `MC254hall_domain.py`. [More information below](#mc254hall_domain.py)
- Lastly, it has a Main Loop that uses the social force model. This loop uses parts of the 

Specific parts of this loop are altered to fit our density-dependent model. [More information below](#density-dependent-model)

### MC254hall\_domain.py

The key parts of constructing a domain are creating `walls` and `destinations`. These properties are defined by their colour and added to the domain using `matplotlib` shapes.

`walls`
- These are black in this code and cannot be crossed by any group. People also have contacts with walls just like they have contacts with other people.

`destinations`
- These are a variation of red in this code and represent where certain groups are trying to go.
- There are 2 main groups in this code, 1 group going out and 1 group going in
    - the group going out has the same destination, the hallway doors which are in the brightest red.
    - the group going in has several destinations for the several aisles they file into and these are depicted in various shades of pink.

### Density-Dependent Model

Not done this yet!
