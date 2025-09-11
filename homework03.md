```py
# Lớp cha (Parent class / Superclass)
class Animal:
    def __init__(self, name):
        self.name = name   # Thuộc tính chung cho mọi động vật

    def speak(self):
        print(f"{self.name} makes a sound")   # Phương thức chung

# Lớp con (Child class / Subclass) kế thừa từ Animal
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)   # Gọi constructor của Animal để gán name
        self.breed = breed       # Thuộc tính riêng của Dog

    # Ghi đè (override) phương thức speak
    def speak(self):
        print(f"{self.name} (a {self.breed}) says: Woof woof!")

# Sử dụng các lớp
animal = Animal("Generic Animal")
animal.speak()

dog = Dog("Buddy", "Golden Retriever")
dog.speak()
```

```
Giải thích từng dòng:
Lớp Animal (cha)

class Animal: → định nghĩa lớp cha tên Animal.

def __init__(self, name): → hàm khởi tạo, nhận tham số name.

self.name = name → lưu tên động vật vào thuộc tính name.

def speak(self): → phương thức chung, in ra tiếng động vật.

👉 Đây là lớp cha: nó có thuộc tính (name) và hành vi (speak) cơ bản.

Lớp Dog (con)

class Dog(Animal): → Dog kế thừa từ Animal.

def __init__(self, name, breed): → constructor của Dog có thêm breed.

super().__init__(name) → gọi lại constructor lớp cha để khởi tạo name.

self.breed = breed → thêm thuộc tính mới riêng cho Dog.

def speak(self): → ghi đè (override) phương thức speak để tiếng kêu thành "Woof woof!".

👉 Dog thừa hưởng thuộc tính/hành vi từ Animal và có thể mở rộng thêm.

Phần sử dụng

animal = Animal("Generic Animal") → tạo 1 object Animal.

animal.speak() → in ra "Generic Animal makes a sound".

dog = Dog("Buddy", "Golden Retriever") → tạo 1 object Dog với name và breed.

dog.speak() → gọi phương thức đã ghi đè, in ra "Buddy (a Golden Retriever) says: Woof woof!".

👉 Nguyên lý kế thừa trong OOP giúp tái sử dụng code (Dog không cần viết lại name và constructor đầy đủ), đồng thời cho phép ghi đè để thay đổi hành vi theo nhu cầu.
```
