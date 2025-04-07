## Factory

### 1. Product (Abstract)

```Python

from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def falar(self) -> str:
        pass

```

### 2. Product (Concrete)

```Python

class Cachorro(Animal):
    def falar(self) -> str:
        return "Au au!"

class Gato(Animal):
    def falar(self) -> str:
        return "Miau!"

```

### 3. Creator (Abstract factory)

```Python

class AnimalFactory(ABC):
    @abstractmethod
    def criar_animal(self) -> Animal:
        pass

```

### 4. Creator (Concrete)

```Python

class CachorroFactory(AnimalFactory):
    def criar_animal(self) -> Animal:
        return Cachorro()

class GatoFactory(AnimalFactory):
    def criar_animal(self) -> Animal:
        return Gato()

```

### 5. Cliente

```Python

def cliente(factory: AnimalFactory) -> None:
    animal = factory.criar_animal()
    print(f"O animal diz: {animal.falar()}")

```

### 3. Example of use

```Python

if __name__ == "__main__":
    cliente(CachorroFactory())  # Saída: O animal diz: Au au!
    cliente(GatoFactory())      # Saída: O animal diz: Miau!


```