# Desafio_DIO_FASTAPI

Objetivo

Criar uma API de Atletas usando FastAPI onde:

Escrevemos primeiro os testes.

Só depois implementamos o código necessário para passar nesses testes.

Usamos pytest e httpx para testes assíncronos.

Banco de dados em SQLite para simplicidade, mas adaptável a Postgres.

Estrutura clara e pronta para Docker.

🗂 Estrutura do Projeto
app/
│── main.py
│── database.py
│── models.py
│── schemas.py
│── crud.py
│── routers/
│     └── atleta.py
tests/
│── __init__.py
│── test_atleta.py
requirements.txt
Dockerfile
pytest.ini

1️⃣ Instalando dependências
pip install fastapi uvicorn sqlalchemy pydantic fastapi-pagination
pip install pytest httpx pytest-asyncio

2️⃣ Criando o Primeiro Teste (tests/test_atleta.py)

Antes de qualquer implementação, escrevemos o teste:

import pytest
from httpx import AsyncClient
from app.main import app
from app.database import Base, engine, SessionLocal

@pytest.fixture(autouse=True, scope="module")
def setup_db():
    Base.metadata.create_all(bind=engine)
    yield
    Base.metadata.drop_all(bind=engine)

@pytest.mark.asyncio
async def test_criar_atleta():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        payload = {
            "nome": "João Silva",
            "cpf": "12345678900",
            "centro_treinamento": "CT Flamengo",
            "categoria": "Profissional"
        }
        response = await ac.post("/atletas/", json=payload)
    
    assert response.status_code == 200
    data = response.json()
    assert data["nome"] == "João Silva"
    assert data["centro_treinamento"] == "CT Flamengo"
    assert data["categoria"] == "Profissional"


Rodando o teste agora:

pytest -v


Vai falhar, porque ainda não temos rota, modelo, banco… Isso é o esperado no TDD.

3️⃣ Implementando Código Mínimo para Passar o Teste
database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "sqlite:///./db.sqlite3"

engine = create_engine(SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

models.py
from sqlalchemy import Column, Integer, String
from app.database import Base

class Atleta(Base):
    __tablename__ = "atletas"

    id = Column(Integer, primary_key=True, index=True)
    nome = Column(String, index=True)
    cpf = Column(String, unique=True, index=True)
    centro_treinamento = Column(String)
    categoria = Column(String)

schemas.py
from pydantic import BaseModel

class AtletaBase(BaseModel):
    nome: str
    cpf: str
    centro_treinamento: str
    categoria: str

class AtletaCreate(AtletaBase):
    pass

class AtletaOut(BaseModel):
    nome: str
    centro_treinamento: str
    categoria: str

    class Config:
        orm_mode = True

crud.py
from sqlalchemy.orm import Session
from app import models, schemas

def criar_atleta(db: Session, atleta: schemas.AtletaCreate):
    novo_atleta = models.Atleta(**atleta.dict())
    db.add(novo_atleta)
    db.commit()
    db.refresh(novo_atleta)
    return novo_atleta

routers/atleta.py
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from app import crud, schemas, database

router = APIRouter(prefix="/atletas", tags=["Atletas"])

@router.post("/", response_model=schemas.AtletaOut)
def criar(atleta: schemas.AtletaCreate, db: Session = Depends(database.get_db)):
    return crud.criar_atleta(db, atleta)

main.py
from fastapi import FastAPI
from app.database import Base, engine
from app.routers import atleta

Base.metadata.create_all(bind=engine)

app = FastAPI(title="API com TDD")

app.include_router(atleta.router)

4️⃣ Rodando o Teste Novamente
pytest -v


Agora ele deve passar ✅

5️⃣ Evoluindo com TDD

Agora você segue o mesmo ciclo para:

Criar teste para listar atletas.

Implementar rota mínima.

Criar teste para tratar exceção de CPF duplicado.

Implementar tratamento no crud.py.

Se quiser, posso já te passar o próximo conjunto de testes + código para incluir:

Query parameters (nome e cpf)

Paginação

Tratamento de IntegrityError com status 303
