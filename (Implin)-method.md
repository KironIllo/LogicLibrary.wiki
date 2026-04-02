# Импликация (Implin)

Код метода

    public bool Implin(bool a, bool b)
    {
        return Or(Not(a), b);
    }

Метод выбирает false только в случае a = true и b = false

> bool a - первый параметр сравнения

> bool b - второй параметр сравнения

При a = true и b = false будет _true_

При a = true и b = true будет _true_