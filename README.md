# dl_basics

Домашние задания по курсу глубокого обучения.

| ДЗ | Тема | Ноутбук |
|----|------|---------|
| 1 | MLP для детекции вредоносного ПО по артефактам памяти (PyTorch) | [hw_1/hw_1.ipynb](hw_1/hw_1.ipynb) |
| 2 | Классификация FashionMNIST на PyTorch Lightning | [hw_2/hw_2.ipynb](hw_2/hw_2.ipynb) |
| 3 | Рейтинг отзывов об отелях: CNN и LSTM на PyTorch Lightning | [hw_3/hw_3.ipynb](hw_3/hw_3.ipynb) |
| 4 | Классификация новостных заголовков: full finetuning, linear probing и LoRA | [hw_4/hw_4.ipynb](hw_4/hw_4.ipynb) |

## Запуск

```bash
pip install -r requirements.txt
```

Каждый ноутбук запускается из своей папки и выполняется сверху вниз.

ДЗ 1: датасет `cybersecurity.csv` лежит рядом с ноутбуком. На CPU полный прогон занимает около 25 минут; при наличии CUDA модель автоматически переносится на GPU.

ДЗ 2: датасет FashionMNIST скачивается сам в `hw_2/data`. На CPU полный прогон занимает около 7 минут.

ДЗ 3: датасет [Trip Advisor Hotel Reviews](https://www.kaggle.com/datasets/andrewmvd/trip-advisor-hotel-reviews) (`tripadvisor_hotel_reviews.csv`) лежит рядом с ноутбуком. На CPU полный прогон занимает около 20 минут.

ДЗ 4: датасет `ai-forever/headline-classification` и модель `cointegrated/rubert-tiny2` скачиваются сами с HuggingFace. На CPU полный прогон занимает около 45 минут.
