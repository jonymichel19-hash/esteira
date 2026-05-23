# esteira
Código para ardoino
define CAPACITIVO 2
#define INDUTIVO 3
#define OTICO 4
#define ESTEIRA 5
#define ATUADOR1 6
#define ATUADOR2 7
#define RESETARMAZEMMETAL 8
#define RESETARMAZEMBRANCO 9
#define RESETARMAZEMPRETO 10
#define ALARME 11

class Armazem {
private:
    int contador;
    int limite;
    int pinoReset;

public:
    Armazem(int pinoReset, int limite = 5) {
        this->contador = 0;
        this->limite = limite;
        this->pinoReset = pinoReset;
        pinMode(pinoReset, INPUT);
    }

    bool verificarDisponibilidade() {
        if (contador >= limite) {
            return false;
        } else {
            contador++;
            return true;
        }
    }

    void resetar() {
        while (!digitalRead(pinoReset));
        while (digitalRead(pinoReset));
        contador = 0;
    }
};

// Classe base para os itens
class Item {
public:
    virtual bool verificarDisponibilidade(Armazem& armazem) = 0;
    virtual void transportar() = 0;
    virtual void resetarArmazem(Armazem& armazem) = 0;
    virtual String nome() = 0;
};

// Subclasse para Metal
class Metal : public Item {
public:
    bool verificarDisponibilidade(Armazem& armazem) override {
        return armazem.verificarDisponibilidade();
    }
    void transportar() override {
        digitalWrite(ESTEIRA, HIGH);
        digitalWrite(ATUADOR1, HIGH);
        digitalWrite(ATUADOR2, LOW);
        while (digitalRead(CAPACITIVO));
    }
    void resetarArmazem(Armazem& armazem) override {
        armazem.resetar();
    }
    String nome() override { return "metal"; }
};

// Subclasse para Branco
class Branco : public Item {
public:
    bool verificarDisponibilidade(Armazem& armazem) override {
        return armazem.verificarDisponibilidade();
    }
    void transportar() override {
        digitalWrite(ESTEIRA, HIGH);
        digitalWrite(ATUADOR1, LOW);
        digitalWrite(ATUADOR2, HIGH);
        while (digitalRead(CAPACITIVO));
    }
    void resetarArmazem(Armazem& armazem) override {
        armazem.resetar();
    }
    String nome() override { return "branco"; }
};

// Subclasse para Preto
class Preto : public Item {
public:
    bool verificarDisponibilidade(Armazem& armazem) override {
        return armazem.verificarDisponibilidade();
    }
    void transportar() override {
        digitalWrite(ESTEIRA, HIGH);
        digitalWrite(ATUADOR1, LOW);
        digitalWrite(ATUADOR2, LOW);
        while (digitalRead(CAPACITIVO));
    }
    void resetarArmazem(Armazem& armazem) override {
        armazem.resetar();
    }
    String nome() override { return "preto"; }
};

class Sistema {
private:
    Armazem armazemMetal;
    Armazem armazemBranco;
    Armazem armazemPreto;

public:
    Sistema() : armazemMetal(RESETARMAZEMMETAL),
                armazemBranco(RESETARMAZEMBRANCO),
                armazemPreto(RESETARMAZEMPRETO) {}

    void setup() {
        pinMode(CAPACITIVO, INPUT);
        pinMode(INDUTIVO, INPUT);
        pinMode(OTICO, OUTPUT);
        pinMode(ESTEIRA, OUTPUT);
        pinMode(ATUADOR1, OUTPUT);
        pinMode(ATUADOR2, OUTPUT);
        pinMode(ALARME, OUTPUT);
        digitalWrite(ESTEIRA, HIGH);
    }

    void loop() {
        if (detectarItem()) {
            Item* item = definirTipoDeItem();
            if (item != nullptr) {
                Armazem& armazem = selecionarArmazem(item->nome());
                if (item->verificarDisponibilidade(armazem)) {
                    item->transportar();
                } else {
                    tocarAlarme(item, armazem);
                }
                digitalWrite(ESTEIRA, HIGH);
                delete item; // liberar memÃ³ria
            }
        }
    }

private:
    bool detectarItem() {
        if (digitalRead(CAPACITIVO)) {
            digitalWrite(ESTEIRA, LOW);
            delay(500);
            return true;
        }
        return false;
    }

    Item* definirTipoDeItem() {
        if (digitalRead(INDUTIVO)) {
            if (digitalRead(OTICO)) return new Metal();
        }
        if (!digitalRead(INDUTIVO)) {
            if (digitalRead(OTICO)) return new Branco();
            else return new Preto();
        }
        return nullptr;
    }

    Armazem& selecionarArmazem(String tipo_item) {
        if (tipo_item == "metal") return armazemMetal;
        if (tipo_item == "branco") return armazemBranco;
        return armazemPreto;
    }

    void tocarAlarme(Item* item, Armazem& armazem) {
        digitalWrite(ALARME, HIGH);
        item->resetarArmazem(armazem);
        digitalWrite(ALARME, LOW);
    }
};

Sistema sistema;

void setup() {
    sistema.setup();
}

void loop() {
    sistema.loop();
}

