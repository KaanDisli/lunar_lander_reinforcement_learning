
This project trains **DDPG** and **TD3** agents on the `LunarLanderContinuous-v2` environment  
to study **over-estimation bias** in continuous control.


to train the ddpg model run: 
    python lunar_lander_ddpg_train.py

to train the td model run:
    python lunar_lander_td_train.py

to run the td model with current weights:
    python .\lunar_lander_run_td.py --ckpt td_llc.pt --episodes 10


