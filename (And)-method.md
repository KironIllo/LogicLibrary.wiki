# Конъюнкция (AND)

Код метода

    public bool And(bool a, bool b)
    {
        return a && b;
    }

Метод выбирает true только в случае true у обоих входных параметров

> bool a - первый параметр сравнения

> bool b - второй параметр сравнения

При a = true и b = false будет _false_

При a = true и b = true будет _true_