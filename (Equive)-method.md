# Эквивалентность (Equive)

Код метода

    public bool Equive(bool a, bool b)
    {
        return Or(And(Not(a), Not(b)), And(a, b));
    }

Метод выбирает true только в случае совпадения входных параметров

> bool a - первый параметр сравнения

> bool b - второй параметр сравнения

При a = true и b = false будет _false_

При a = true и b = true будет _true_