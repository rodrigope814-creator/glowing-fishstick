# glowing-fishstick
Criação de um projeto de Sistema de Gestão de Atendimentos e Agendamentos
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(150) NOT NULL,
  email VARCHAR(200) UNIQUE NOT NULL,
  senha_hash VARCHAR(200) NOT NULL,
  papel VARCHAR(50) DEFAULT 'user'
);

CREATE TABLE services (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(150) NOT NULL,
  duracao_minutos INT NOT NULL,
  preco NUMERIC(10,2) DEFAULT 0
);

CREATE TABLE atendimentos (
  id SERIAL PRIMARY KEY,
  client_name VARCHAR(150) NOT NULL,
  service_id INT REFERENCES services(id),
  descricao TEXT,
  status VARCHAR(30) DEFAULT 'pendente'
);

CREATE TABLE agendamentos (
  id SERIAL PRIMARY KEY,
  atendimento_id INT REFERENCES atendimentos(id) ON DELETE CASCADE,
  user_id INT REFERENCES users(id),
  start_datetime TIMESTAMP NOT NULL,
  end_datetime TIMESTAMP NOT NULL,
  local VARCHAR(200),
  status VARCHAR(30) DEFAULT 'agendado',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
