this enhanced version includes ongoing experiments implementing curriculum learning (multilevel learnings), individual Q_matrix and social learning

the main idea is to create a model including social interactions and global rewards that are able to converge even in a highly dimensional state space

future ideas are that of turning it into a competitive reward with finite resources model insteaad of a coop one.

the model is currently ongoing and is not guaranteeed to be working atm

change log:

-added ema to matrix weight for curriculum learning

to do:

-add random updates sampled from poissonian clocks with rates based on information quality

-parameter sweep on the new params

-check information propagation

current results: 

Q-matrix with learner fraction at 0.5 and only social learning 

<img width="621" height="402" alt="Screenshot 2026-12-23 104745" src="https://github.com/user-attachments/assets/298a1dbb-5db5-4e58-ab01-78618006a961" />

Q-matrix with both social and curriculum learning on (preliminary results)

<img width="625" height="410" alt="Screenshot 2026-12-23 104750" src="https://github.com/user-attachments/assets/e803dadf-8c0d-475a-bd94-a5697448721d" />

