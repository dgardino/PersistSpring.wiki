![Modelo Banco PersistSpring](http://189.3.93.180/imgSport/modelo.jpeg)

Script para criacao do Banco de Dados:

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='TRADITIONAL,ALLOW_INVALID_DATES';

DROP SCHEMA IF EXISTS `bd_jpa` ;
CREATE SCHEMA IF NOT EXISTS `bd_jpa` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
USE `bd_jpa` ;

-- -----------------------------------------------------
-- Table `bd_jpa`.`CLIENTE`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`CLIENTE` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`CLIENTE` (
  `ID_CLIENTE` INT NOT NULL,
  `NOME` VARCHAR(45) NULL,
  `CPF` VARCHAR(45) NULL,
  `CNPJ` VARCHAR(45) NULL,
  `TIPO_CLIENTE` VARCHAR(45) NULL,
  PRIMARY KEY (`ID_CLIENTE`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `bd_jpa`.`PEDIDO`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`PEDIDO` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`PEDIDO` (
  `ID_PEDIDO` INT NOT NULL,
  `DATA` DATETIME NULL,
  `CLIENTE_ID_CLIENTE` INT NOT NULL,
  PRIMARY KEY (`ID_PEDIDO`, `CLIENTE_ID_CLIENTE`),
  INDEX `fk_PEDIDO_CLIENTE1_idx` (`CLIENTE_ID_CLIENTE` ASC),
  CONSTRAINT `fk_PEDIDO_CLIENTE1`
    FOREIGN KEY (`CLIENTE_ID_CLIENTE`)
    REFERENCES `bd_jpa`.`CLIENTE` (`ID_CLIENTE`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `bd_jpa`.`PRODUTO`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`PRODUTO` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`PRODUTO` (
  `ID_PRODUTO` INT NOT NULL,
  `DESCRICAO` VARCHAR(45) NULL,
  `VALOR` FLOAT NULL,
  PRIMARY KEY (`ID_PRODUTO`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `bd_jpa`.`FORNECEDOR`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`FORNECEDOR` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`FORNECEDOR` (
  `ID_FORNECEDOR` INT NOT NULL,
  `NOME` VARCHAR(45) NULL,
  PRIMARY KEY (`ID_FORNECEDOR`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `bd_jpa`.`FORNECEDOR_PRODUTO`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`FORNECEDOR_PRODUTO` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`FORNECEDOR_PRODUTO` (
  `FORNECEDOR_ID_FORNECEDOR` INT NOT NULL,
  `PRODUTO_ID_PRODUTO` INT NOT NULL,
  PRIMARY KEY (`FORNECEDOR_ID_FORNECEDOR`, `PRODUTO_ID_PRODUTO`),
  INDEX `fk_FORNECEDOR_has_PRODUTO_PRODUTO1_idx` (`PRODUTO_ID_PRODUTO` ASC),
  INDEX `fk_FORNECEDOR_has_PRODUTO_FORNECEDOR_idx` (`FORNECEDOR_ID_FORNECEDOR` ASC),
  CONSTRAINT `fk_FORNECEDOR_has_PRODUTO_FORNECEDOR`
    FOREIGN KEY (`FORNECEDOR_ID_FORNECEDOR`)
    REFERENCES `bd_jpa`.`FORNECEDOR` (`ID_FORNECEDOR`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_FORNECEDOR_has_PRODUTO_PRODUTO1`
    FOREIGN KEY (`PRODUTO_ID_PRODUTO`)
    REFERENCES `bd_jpa`.`PRODUTO` (`ID_PRODUTO`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `bd_jpa`.`ITEM_PEDIDO`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `bd_jpa`.`ITEM_PEDIDO` ;

CREATE TABLE IF NOT EXISTS `bd_jpa`.`ITEM_PEDIDO` (
  `PEDIDO_ID_PEDIDO` INT NOT NULL,
  `PEDIDO_CLIENTE_ID_CLIENTE` INT NOT NULL,
  `PRODUTO_ID_PRODUTO` INT NOT NULL,
  PRIMARY KEY (`PEDIDO_ID_PEDIDO`, `PEDIDO_CLIENTE_ID_CLIENTE`, `PRODUTO_ID_PRODUTO`),
  INDEX `fk_PEDIDO_has_PRODUTO_PRODUTO1_idx` (`PRODUTO_ID_PRODUTO` ASC),
  INDEX `fk_PEDIDO_has_PRODUTO_PEDIDO1_idx` (`PEDIDO_ID_PEDIDO` ASC, `PEDIDO_CLIENTE_ID_CLIENTE` ASC),
  CONSTRAINT `fk_PEDIDO_has_PRODUTO_PEDIDO1`
    FOREIGN KEY (`PEDIDO_ID_PEDIDO` , `PEDIDO_CLIENTE_ID_CLIENTE`)
    REFERENCES `bd_jpa`.`PEDIDO` (`ID_PEDIDO` , `CLIENTE_ID_CLIENTE`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_PEDIDO_has_PRODUTO_PRODUTO1`
    FOREIGN KEY (`PRODUTO_ID_PRODUTO`)
    REFERENCES `bd_jpa`.`PRODUTO` (`ID_PRODUTO`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

USE `bd_jpa` ;

-- -----------------------------------------------------
-- Placeholder table for view `bd_jpa`.`view1`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bd_jpa`.`view1` (`id` INT);

-- -----------------------------------------------------
-- View `bd_jpa`.`view1`
-- -----------------------------------------------------
DROP VIEW IF EXISTS `bd_jpa`.`view1` ;
DROP TABLE IF EXISTS `bd_jpa`.`view1`;
USE `bd_jpa`;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
