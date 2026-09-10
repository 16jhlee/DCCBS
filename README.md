# DCCBS: In-Depth Cluster Conflict-Based Search for Multi-Agent Path Finding

An improvement technique of Conflict-Based Search (CBS) [1] for Multi-Agent Path Finding (MAPF).
DCCBS extends cluster-based conflict reasoning by searching **in depth**: instead of reasoning about a cluster of
conflicting agents at a fixed depth, DCCBS explores clusters up to a configurable *search range* and gradually
*decays* this range as the high-level search progresses. This allows the solver to
(i) obtain stronger admissible heuristics early in the search, when the constraint tree is still small; and
(ii) reduce the overhead of cluster reasoning later, when many high-level nodes have already been expanded.

DCCBS is implemented on top of CBSH2-RTC [2] and CHBP [3], and seamlessly integrates with all of their existing
techniques (prioritizing conflicts, bypassing conflicts, WDG heuristics, target reasoning, and generalized rectangle
and corridor reasoning).

If you use this code in your work, please cite our paper:

```bibtex
@article{lee2026depth,
  title={In-Depth Cluster Conflict-Based Search for Multi-Agent Path Finding},
  author={Lee, Jaeho and Park, Junwoo and Jeong, Byeong-Min and Jang, Dae-Sung and Choi, Han-Lim},
  journal={IEEE Transactions on Automation Science and Engineering},
  year={2026},
  publisher={IEEE}
}
```


## Requirements
The implementation requires the external libraries: [CMake](https://cmake.org) and [Boost](https://www.boost.org/).

If you are using Ubuntu, you can install them simply by:
```shell script
sudo apt-get install cmake
sudo apt-get install libboost-all-dev
```
If you are using Mac, you can install them simply by:
```shell script
brew install cmake
brew install boost
```
If the above methods do not work, you can also follow the instructions
on the [CMake](https://cmake.org) or [Boost](https://www.boost.org/) website and install it manually.


## Compiling and Running
The current implementation is compiled with CMake, you can compile it from the directory of the source code by:
```shell script
cmake -DCMAKE_BUILD_TYPE=RELEASE .
make -j
```

Our implementation is based on [CBSH2-RTC](https://github.com/Jiaoyang-Li/CBSH2-RTC), the leading optimal solver for
MAPF, and its cluster-heuristic extension [CHBP](https://github.com/bshen95/CBSH2-RTC-CHBP).
By default, the solver runs the best variant reported in [2] (i.e., using
prioritizing conflicts,
bypassing conflicts,
WDG heuristics,
target reasoning, and
generalized rectangle and corridor reasoning).
On top of this best variant, the algorithm is selected with the flag `--cluster_heuristics`, which supports the following options:

* `N`: CBSH2-RTC (without any modifications).
* `CH`: CBSH2-RTC + Cluster Heuristic only.
* `BP`: CBSH2-RTC + Bypass only.
* `CHBP`: CBSH2-RTC + Cluster Heuristic and Bypass [3].
* `DCCBS`: CBSH2-RTC + In-Depth Cluster reasoning with decaying search range (**our algorithm**).

Our final algorithm DCCBS runs by:
```shell script
./cbs -m random-32-32-20.map -a random-32-32-20-random-1.scen -o test.csv -k 30 -t 60 --cluster_heuristics=DCCBS -h 3 -r 1 -p 10 -l 1
```
- `-m`: the map file from the MAPF benchmark
- `-a`: the scenario file from the MAPF benchmark
- `-o`: the output file that contains the search statistics
- `-k`: the number of agents
- `-t`: runtime limit (in seconds)
- `--cluster_heuristics`: the cluster reasoning algorithm (`DCCBS` for our algorithm)

### DCCBS-specific parameters

| Flag | Long option | Default | Description |
|------|-------------|---------|-------------|
| `-h` | `--search_range` | 1 | Initial (maximum) in-depth search range for cluster reasoning. Values larger than the number of agents are clipped to the number of agents. |
| `-r` | `--search_decaying_rate` | 0 | Amount by which the search range is decreased at every decaying step. `0` disables decaying (fixed search range). |
| `-p` | `--search_decaying_period` | 10 | Number of high-level node expansions between two consecutive decaying steps. |
| `-l` | `--min_search_range` | 1 | Lower bound of the search range. Once the range would drop below this value, it is fixed to `min_search_range` for the rest of the search. |

The decaying schedule works as follows: every `search_decaying_period` high-level expansions, the current search range
is reduced by `search_decaying_rate`, but never below `min_search_range`. Setting `--search_range=1` together with
`--search_decaying_rate=0` reproduces the fixed-depth cluster reasoning of CHBP.

### Other useful options
```shell script
./cbs --help
```
prints all available options. Commonly used ones include:
- `--outputPaths <file>`: write the solution paths to a file
- `-s, --screen <0|1|2>`: screen output (0: none; 1: results; 2: all)
- `-d, --seed <int>`: random seed
- `--stats <bool>`: write additional search statistics to the output file
- `--nodeLimit <int>`: limit on the number of high-level nodes
- `--sipp <bool>`: use SIPP instead of space-time A* as the low-level solver


## Dataset
To test the code on more instances or easily reproduce our experiments,
we include the MAPF instances downloaded from the [MAPF benchmark](https://movingai.com/benchmarks/mapf/index.html).
In particular, the format of the scen files is explained [here](https://movingai.com/benchmarks/formats.html).
For a given number of agents k, the first k rows of the scen file are used to generate the k pairs of start and target locations.

All maps and scenario files are included in the "/dataset" folder.


## Guideline
Here, we give a short guideline in order to access our codes:

- Our implementation mainly modifies the following files:
  - "/inc/CBS.h", "/src/CBS.cpp": decaying schedule of the search range in the high-level loop (`CBS::solve()`)
  - "/inc/CBSHeuristic.h", "/src/CBSHeuristic.cpp": in-depth cluster reasoning bounded by `search_range`
  - "/src/driver.cpp": command-line options for DCCBS
- We provide bash scripts that automatically run all experiments reported in our paper.
The bash script also creates a "/results" folder under the current directory, and all results will appear in this folder.
To reproduce our experiments, please run:
  - ```shell script
    bash ./run_all_experiments.sh
    ```
- To visualize the experimental results or reproduce the plots in our paper,
we provide bash and python scripts. For python scripts, we require the external libraries: [pandas](https://pandas.pydata.org),
[NumPy](https://numpy.org), [matplotlib](https://matplotlib.org) and [jupyter](https://jupyter.org).
Please install them properly. Once installed, please go to the "/analysis" folder:
  - run bash scripts to merge all experimental results.
      ```shell script
      bash ./merge_results.sh
      ```
  - use python scripts in "/analysis/experiments.ipynb" to generate plots to "/analysis/fig"
      ```shell script
      jupyter notebook experiments.ipynb
      ```


## License
The software is released under the USC – Research License. See the LICENSE file for details.


## References

[1] Guni Sharon, Roni Stern, Ariel Felner, and Nathan R. Sturtevant.
Conflict-Based Search for Optimal Multi-Agent Pathfinding.
Artificial Intelligence, 219:40–66, 2015.

[2] Jiaoyang Li, Daniel Harabor, Peter J. Stuckey, and Sven Koenig.
Pairwise Symmetry Reasoning for Multi-Agent Path Finding Search.
Artificial Intelligence, 301: 103574, 2021.

[3] Bojie Shen, Zhe Chen, Jiaoyang Li, Muhammad Aamir Cheema, Daniel D. Harabor, and Peter J. Stuckey.
Beyond Pairwise Reasoning in Multi-Agent Path Finding.
In Proceedings of the International Conference on Automated Planning and Scheduling (ICAPS), 2023.
