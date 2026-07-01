1
cREATE table if not EXISTS cliente
	id INTEGER PRIMARY KEY AUTOINCREMENT,
	nome TEXT NOT NULL,
	telefone TEXT NOT NULL, cpf TEXT NOT NULL UNIQUE );
	cep text not null,
    cpf text nott null UNIQUE );
INSERT INTO cliente (nome, telefone, cpf) VALUES
('DAVID', '4599999994', '000.000.000-65'),
('MATEUS', '4567676767', '676.676.676.66'),
('HENRIQUE', '4542424242', '626.626.626.62'),
('LUIS', '454242424242', '424.424.424.42');

SELECT * FROM cliente;

2
CREATE TABLE IF NOT EXISTS movimento
(
  ID INTERGER PRiMARY KEY AUTOINCREMENT,
  curso TEXT NOT NULL,
  matrícula TEXT nOT NULL UNIQUE);
 INSERT INTO movimento (ID, curso, matrícula ) VALUES ('89', 'volei', 'inform. cliente');

 3
 CREATE TABLE IF NOT EXISTS treinador
(
  id INTERGER PRIMARY KEY AUTOINCREMENT,
  pldt text null UNIQUE);
 INSERT INTO treinador (PLDT) VALUES ('treinamento', 'pldt');

 4
 CREATE TABLE IF NOT EXISTS prontuario
(
	id INTERGER PRIMARY KEY AUTOINCREMENT,
  	prontuario text null UNIQUE);
INSERT INTO prontuario (prontuario, AVmedica) VALUES ('Doutor, aprovação');
