# Run the game yourself
1. Download [https://github.com/StS-Apotheosis/Apotheosis](Apotheosis)
2. 
```bash
cd Apotheosis
git clone git@github.com:top-mind/sts1-ai.git replay
# 4x k-value, used in 50BCNDUU8GIU5, very slow in hard combats (bosses and elites)
./play --search full --search-recipe replay/<SEED>/recipe_full_max.json --seed <SEED>
# 2x k-value, slower but smarter than default `--search full`, replaced when predicted winning rate is high (>= 90% i.e.)
./play --search full --search-recipe replay/<SEED>/recipe_full_max.json --resume
```
# Replay the game
TBD
