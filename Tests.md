# Запуск тестов

Для запуска тестов нужно [установить](https://github.com/KironIllo/LogicLibrary/wiki/Installing) библиотеку.

Пример тестов методов библиотеки:

    namespace LibTest
    {
        [TestClass]
        public sealed class Test1
        {
            //TestD == Done
            //TestF == Failed
            //TT == true true / TF == true false / FT == false true / FF == false false
            LogicClass logicFT = new LogicClass();
            [TestMethod]
            public void TestAndDTT()
            {
                Assert.AreEqual(true, logicFT.And(true, true));
            }
            [TestMethod]
            public void TestAndDTF()
            {
                Assert.AreEqual(false, logicFT.And(true, false));
            }
            [TestMethod]
            public void TestAndDFT()
            {
                Assert.AreEqual(false, logicFT.And(false, true));
            }
            [TestMethod]
            public void TestAndDFF()
            {
                Assert.AreEqual(false, logicFT.And(false, false));
            }
            [TestMethod]
            public void TestOrDTT()
            {
                Assert.AreEqual(true, logicFT.Or(true, true));
            }
            [TestMethod]
            public void TestOrDTF()
            {
                Assert.AreEqual(true, logicFT.Or(true, false));
            }
            [TestMethod]
            public void TestOrDFT()
            {
                Assert.AreEqual(true, logicFT.Or(false, true));
            }
            [TestMethod]
            public void TestOrDFF()
            {
                Assert.AreEqual(false, logicFT.Or(false, false));
            }
            [TestMethod]
            public void TestNotDT()
            {
                Assert.AreEqual(false, logicFT.Not(true));
            }
            [TestMethod]
            public void TestNotDF()
            {
                Assert.AreEqual(true, logicFT.Not(false));
            }
            [TestMethod]
            public void TestEquiveDTT()
            {
                Assert.AreEqual(true, logicFT.Equive(true, true));
            }
            [TestMethod]
            public void TestEquiveDTF()
            {
                Assert.AreEqual(false, logicFT.Equive(true, false));
            }
            [TestMethod]
            public void TestEquiveDFT()
            {
                Assert.AreEqual(false, logicFT.Equive(false, true));
            }
            [TestMethod]
            public void TestEquiveDFF()
            {
                Assert.AreEqual(true, logicFT.Equive(false, false));
            }
            [TestMethod]
            public void TestImplinDTT()
            {
                Assert.AreEqual(true, logicFT.Implin(true, true));
            }
            [TestMethod]
            public void TestImplinDTF()
            {
                Assert.AreEqual(false, logicFT.Implin(true, false));
            }
            [TestMethod]
            public void TestImplinDFT()
            {
                Assert.AreEqual(true, logicFT.Implin(false, true));
            }
            [TestMethod]
            public void TestImplinDFF()
            {
                Assert.AreEqual(true, logicFT.Implin(false, false));
            }
        }
    }
