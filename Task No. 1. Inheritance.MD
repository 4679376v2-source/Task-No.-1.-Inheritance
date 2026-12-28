# Родительский класс
class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []


# Дочерний класс: Лекторы
class Lecturer(Mentor):
    pass


# Дочерний класс: Эксперты (ревьюеры)
class Reviewer(Mentor):
    pass


# --- Проверка из условия задачи ---
lecturer = Lecturer('Иван', 'Иванов')
reviewer = Reviewer('Пётр', 'Петров')

print(isinstance(lecturer, Mentor))  # True
print(isinstance(reviewer, Mentor))  # True
print(lecturer.courses_attached)     # []
print(reviewer.courses_attached)     # []