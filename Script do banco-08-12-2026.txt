Create database `site_juridico_banco`;

CREATE TABLE `TabelaAdministrador` (
	`idAdministrador`	INT NOT NULL AUTO_INCREMENT,
	`nomeAdministrador`	VARCHAR (100)  NOT NULL,
	`senhaAdministrador` VARCHAR (15) NOT NULL,
	`contatoAdministrador` VARCHAR (100)  NOT NULL,
    `registroAdministrador` VARCHAR(100) NOT NULL,
	PRIMARY KEY(`idAdministrador`)
    );

CREATE TABLE `TabelaAdvogadosAssociados` (
    `idAdvogadosAssociados` INT NOT NULL AUTO_INCREMENT,
    `NomeAdvogadosAssociados` VARCHAR(100) NOT NULL,
    `CPF_AdvogadosAssociados` VARCHAR(14) NOT NULL,
    `ContatoAdvogadosAssociados` VARCHAR(50) NOT NULL,
    `DadosJuridicosAdvogadosAssociados` VARCHAR(255) NOT NULL,
    `RegistroAdvogadosAssociados` VARCHAR(30) NOT NULL,
    PRIMARY KEY (`idAdvogadosAssociados`)
) ;

ALTER TABLE TabelaAdvogadosAssociados
ADD COLUMN SenhaAdvogadosAssociados VARCHAR(255) NOT NULL;

CREATE TABLE `TabelaCliente` (
    `idCliente` INT NOT NULL AUTO_INCREMENT,
    `NomeCliente` VARCHAR(100) NOT NULL,
    `SenhaCliente` INT NOT NULL,
    `CPF_Cliente` VARCHAR(14) NOT NULL,
    `EnderecoClientes` VARCHAR(100) NOT NULL,
    `ContatoCliente` VARCHAR(50) NOT NULL,
    `DadosJuridicosClientes` VARCHAR(200) NOT NULL,
    PRIMARY KEY (`idCliente`)
) ;

drop table `tabelacliente`;

ALTER TABLE TabelaCliente        MODIFY SenhaCliente        VARCHAR(255) NOT NULL;
ALTER TABLE TabelaAdministrador  MODIFY senhaAdministrador  VARCHAR(255) NOT NULL;

ALTER TABLE TabelaCliente ADD UNIQUE (CPF_Cliente);

CREATE TABLE TabelaSolicitacao (
    idSolicitacao INT NOT NULL AUTO_INCREMENT,
    protocolo VARCHAR(30)  NOT NULL UNIQUE,
    nome      VARCHAR(100) NOT NULL,
    email     VARCHAR(100) NOT NULL,
    telefone  VARCHAR(20)  NOT NULL,
    area      VARCHAR(50)  NOT NULL,
    urgencia  VARCHAR(20)  NOT NULL DEFAULT 'Normal',
    mensagem  TEXT         NOT NULL,
    status    VARCHAR(20)  NOT NULL DEFAULT 'nova',
    criadoEm  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (idSolicitacao)
);

CREATE TABLE `TabelaSiteJuridico` (
    `idSite` INT NOT NULL AUTO_INCREMENT,
    `EstruturaSiteJuridico` VARCHAR(255) NOT NULL,
    PRIMARY KEY (`idSite`)
);

select * from `tabelacliente`;
select * from `TabelaAdvogadosAssociados`;