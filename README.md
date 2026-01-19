# Reinforcement Learning

Домашние задания по RL.

## Структура

### 1. Cross-Entropy (`crossentropy/`)
- Табличный Cross-Entropy метод
- Deep Cross-Entropy с MLPClassifier
- Gymnasium API

**Стек:** Gymnasium, NumPy, Scikit-learn

### 2. Value/Policy Iteration (`policyiteration/`)
- MDP класс с `transition_probs`, `rewards`
- Value Iteration через Bellman operator
- Доказательство сходимости (теорема Банаха)

**Стек:** NumPy, Gymnasium, Graphviz

### 3. Q-Learning (`q-learning/`)
- Табличный Q-Learning
- Дискретизация continuous states (CartPole)

**Стек:** Gymnasium, NumPy

### 4. Deep Q-Learning (`deepq-learning/`)
- DQN с experience replay и target network
- Replay buffer, Atari wrappers
- TD loss: `L = (Q(s,a) - (r + γ max_a' Q'(s',a')))²`

**Стек:** PyTorch, Gymnasium, OpenCV

### 5. A2C (`policygradient/`)
- Advantage Actor-Critic
- Параллельные Atari окружения (EnvBatch)
- Двухголовая архитектура: policy + value

**Стек:** PyTorch, Gymnasium, Multiprocessing

## Алгоритмы

| Метод | Type | State | Action | Policy |
|-------|------|-------|--------|--------|
| Cross-Entropy | Model-free | Discrete/Cont | Discrete | Stochastic |
| Value Iteration | Model-based | Discrete | Discrete | Deterministic |
| Q-Learning | Model-free | Discrete | Discrete | ε-greedy |
| DQN | Model-free | Continuous | Discrete | ε-greedy |
| A2C | Model-free | Continuous | Discrete | Stochastic |

## Требования

```bash
pip install -r requrements.txt
```

Основные: `gymnasium`, `torch`, `numpy`, `opencv-python`, `scikit-learn`