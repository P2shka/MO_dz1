### dz1-attention.ipynb
реализацию см. в местах комментов в файле  
самое сложное решение в todo 3: выбор значения для маски, мне потребовалось время чтобы понять что надо выбрать `-inf`

### dz1-bughunt.ipynb
seed = 42

| Код с ошибкой | Ошибка |
| :--- | :--- |
| `position = torch.arange(1, length + 1, dtype=torch.float32).unsqueeze(1)` | Должно быть `0` вместо `1` и `length` вместо `length + 1` |
| `mean = x.mean(dim=0, keepdim=True)`<br>`var = x.var(dim=0, keepdim=True, unbiased=False)` | Должно быть `dim=-1` вместо `dim=0` |
| `weights = torch.softmax(scores, dim=-2)` | Должно быть `dim=-1` вместо `dim=-2` |

![image](Кривая&#32;потерь.png)
