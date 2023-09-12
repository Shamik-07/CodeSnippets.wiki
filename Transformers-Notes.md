# Debugging Training Pipeline

![image](https://github.com/shamik-biswas-rft/CodeSnippets/assets/77488790/1fef89c4-8d74-4741-b9a5-ee414d544796)

```py
for batch in trainer.get_train_dataloader():
    break

batch = {k: v.to(device) for k, v in batch.items()}
trainer.create_optimizer()

for _ in range(20):
    outputs = trainer.model(**batch)
    loss = outputs.loss
    loss.backward()
    trainer.optimizer.step()
    trainer.optimizer.zero_grad()
```