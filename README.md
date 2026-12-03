this enhanced version includes ongoing experiments implementing curriculum learning, individual Q_matrix and social learning

the main idea is to create a model including social interactions and global rewards that are able to converge even in a highly dimensional state space

the model is currently ongoing and is not guaranteeed to be working atm

change log:

-added ema to matrix weight for curriculum learning

to do:

-add random updates sampled from poissonian clocks with rates based on information quality

-add multilevel learning

-check information propagation

