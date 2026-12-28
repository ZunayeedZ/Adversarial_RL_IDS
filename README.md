# Adversarial RL for Intrusion Detection

A PPO agent learns to disguise network attacks so that a neural-network intrusion detection system (IDS) misses them. The IDS is then retrained on the disguised attacks and tested again, including against a new agent that has adapted to it.

**Data:** NSL-KDD (125,973 training rows, 22,544 test rows). Results are means over 5 random seeds, with changes of up to ±0.5 standard deviations per numeric feature.

| Share of attacks missed (lower is better) | Baseline IDS | Retrained IDS |
|---|---|---|
| No changes | 33% | 31% |
| Random changes | 31% | 8% |
| Agent trained on the baseline | 57% | 11% |
| New agent trained on the retrained IDS | n/a | 40% |

Clean test accuracy: 78.0% baseline, 79.4% retrained. AUC: 0.908 baseline, 0.892 retrained.

**Takeaway:** retraining stops the original attacker, but an attacker that adapts still gets through often.

![Results](results.png)

## Run it

```
pip install -r requirements.txt
jupyter notebook adversarial_rl_ids.ipynb
```

The notebook downloads the data if the files are not in the folder. A full run took about 8 minutes on a 2-core CPU.

## Limits

Changes are made to feature values, not real packets, so some altered records may not be possible in practice. NSL-KDD is an old dataset.

## Correction

An earlier version used the dataset's difficulty score as the label and left the real label among the inputs. It also encoded training and test data separately, and built adversarial examples from the test set. Its results were not valid and have been replaced.
