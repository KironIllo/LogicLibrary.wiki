# Дизъюнкция (or)

Код метода

    public bool Or(bool a, bool b)
    {
        return a || b;
    }

Метод выбирает false только в случае false у обоих входных параметров

> bool a - первый параметр сравнения

> bool b - второй параметр сравнения

При a = true и b = false будет _true_

При a = false и b = false будет _false_