--
-- Base de datos: `software2`
--
CREATE DATABASE IF NOT EXISTS `software2` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `software2`;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `CasaRural`
--

CREATE TABLE `CasaRural` (
  `codigo` int(11) NOT NULL,
  `poblacion` varchar(45) DEFAULT NULL,
  `noDormitorios` varchar(45) DEFAULT NULL,
  `noCocinas` varchar(45) DEFAULT NULL,
  `noBaños` varchar(45) DEFAULT NULL,
  `noComedores` varchar(45) DEFAULT NULL,
  `noPlazas` varchar(45) DEFAULT NULL,
  `descripcion` varchar(45) DEFAULT NULL,
  `Propietario_cedula` varchar(100) NOT NULL,
  `estado` varchar(45) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Cocina`
--

CREATE TABLE `Cocina` (
  `codigo` int(11) NOT NULL,
  `tieneLavajillas` varchar(45) DEFAULT NULL,
  `tieneLavadora` varchar(45) DEFAULT NULL,
  `CasaRural_codigo` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `DisponibildadCasa`
--

CREATE TABLE `DisponibildadCasa` (
  `idDisponibildadCasa` int(11) NOT NULL,
  `fechaInicio` datetime DEFAULT NULL,
  `fechaFin` datetime DEFAULT NULL,
  `estado` varchar(45) DEFAULT NULL,
  `CasaRural_codigo` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Dormitorio`
--

CREATE TABLE `Dormitorio` (
  `codigo` int(11) NOT NULL,
  `noCamasDobles` varchar(45) DEFAULT NULL,
  `noCamasSencillas` varchar(45) DEFAULT NULL,
  `precio` varchar(45) DEFAULT NULL,
  `CasaRural_codigo` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Paquete`
--

CREATE TABLE `Paquete` (
  `idPaquete` int(11) NOT NULL,
  `periodo` varchar(45) DEFAULT NULL,
  `precio` varchar(45) DEFAULT NULL,
  `paqueteEntero` varchar(45) DEFAULT NULL,
  `soloDormitorios` varchar(45) DEFAULT NULL,
  `CasaRural_codigo` int(11) NOT NULL,
  `Reserva_noReserva` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Propietario`
--

CREATE TABLE `Propietario` (
  `cedula` varchar(100) NOT NULL,
  `usuario` varchar(45) DEFAULT NULL,
  `clave` varchar(45) DEFAULT NULL,
  `cuentaCorriente` varchar(45) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Reserva`
--

CREATE TABLE `Reserva` (
  `noReserva` int(11) NOT NULL,
  `fechaInicioReserva` varchar(50) DEFAULT NULL,
  `estadoPago` varchar(45) DEFAULT NULL,
  `casaEntera` varchar(45) DEFAULT NULL,
  `precio` varchar(45) DEFAULT NULL,
  `estadoReserva` varchar(45) DEFAULT NULL,
  `Usuario_cedula` int(11) NOT NULL,
  `fechaFinReserva` varchar(50) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `ReservaD`
--

CREATE TABLE `ReservaD` (
  `codigo` int(11) NOT NULL,
  `importe` varchar(45) DEFAULT NULL,
  `Reserva_noReserva` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `Usuario`
--

CREATE TABLE `Usuario` (
  `cedula` int(11) NOT NULL,
  `telefono` varchar(45) DEFAULT NULL,
  `nombreCompleto` varchar(255) DEFAULT NULL,
  `direccion` varchar(200) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Índices para tablas volcadas
--

--
-- Indices de la tabla `CasaRural`
--
ALTER TABLE `CasaRural`
  ADD PRIMARY KEY (`codigo`),
  ADD KEY `fk_CasaRural_Propietario1_idx` (`Propietario_cedula`);

--
-- Indices de la tabla `Cocina`
--
ALTER TABLE `Cocina`
  ADD PRIMARY KEY (`codigo`),
  ADD KEY `fk_Cocina_CasaRural_idx` (`CasaRural_codigo`);

--
-- Indices de la tabla `DisponibildadCasa`
--
ALTER TABLE `DisponibildadCasa`
  ADD PRIMARY KEY (`idDisponibildadCasa`),
  ADD KEY `fk_DisponibildadCasa_CasaRural1_idx` (`CasaRural_codigo`);

--
-- Indices de la tabla `Dormitorio`
--
ALTER TABLE `Dormitorio`
  ADD PRIMARY KEY (`codigo`),
  ADD KEY `fk_Dormitorio_CasaRural1_idx` (`CasaRural_codigo`);

--
-- Indices de la tabla `Paquete`
--
ALTER TABLE `Paquete`
  ADD PRIMARY KEY (`idPaquete`),
  ADD KEY `fk_Paquete_CasaRural1_idx` (`CasaRural_codigo`),
  ADD KEY `fk_Paquete_Reserva1_idx` (`Reserva_noReserva`);

--
-- Indices de la tabla `Propietario`
--
ALTER TABLE `Propietario`
  ADD PRIMARY KEY (`cedula`);

--
-- Indices de la tabla `Reserva`
--
ALTER TABLE `Reserva`
  ADD PRIMARY KEY (`noReserva`),
  ADD KEY `fk_Reserva_Usuario1_idx` (`Usuario_cedula`);

--
-- Indices de la tabla `ReservaD`
--
ALTER TABLE `ReservaD`
  ADD PRIMARY KEY (`codigo`),
  ADD KEY `fk_ReservaD_Reserva1_idx` (`Reserva_noReserva`);

--
-- Indices de la tabla `Usuario`
--
ALTER TABLE `Usuario`
  ADD PRIMARY KEY (`cedula`);

--
-- AUTO_INCREMENT de las tablas volcadas
--

--
-- AUTO_INCREMENT de la tabla `CasaRural`
--
ALTER TABLE `CasaRural`
  MODIFY `codigo` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=21;
--
-- AUTO_INCREMENT de la tabla `Cocina`
--
ALTER TABLE `Cocina`
  MODIFY `codigo` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=5;
--
-- AUTO_INCREMENT de la tabla `DisponibildadCasa`
--
ALTER TABLE `DisponibildadCasa`
  MODIFY `idDisponibildadCasa` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT de la tabla `Dormitorio`
--
ALTER TABLE `Dormitorio`
  MODIFY `codigo` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;
--
-- AUTO_INCREMENT de la tabla `Paquete`
--
ALTER TABLE `Paquete`
  MODIFY `idPaquete` int(11) NOT NULL AUTO_INCREMENT;
--
-- AUTO_INCREMENT de la tabla `Reserva`
--
ALTER TABLE `Reserva`
  MODIFY `noReserva` int(11) NOT NULL AUTO_INCREMENT;
--
-- Restricciones para tablas volcadas
--

--
-- Filtros para la tabla `CasaRural`
--
ALTER TABLE `CasaRural`
  ADD CONSTRAINT `fk_CasaRural_Propietario1` FOREIGN KEY (`Propietario_cedula`) REFERENCES `Propietario` (`cedula`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `Cocina`
--
ALTER TABLE `Cocina`
  ADD CONSTRAINT `fk_Cocina_CasaRural` FOREIGN KEY (`CasaRural_codigo`) REFERENCES `CasaRural` (`codigo`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `DisponibildadCasa`
--
ALTER TABLE `DisponibildadCasa`
  ADD CONSTRAINT `fk_DisponibildadCasa_CasaRural1` FOREIGN KEY (`CasaRural_codigo`) REFERENCES `CasaRural` (`codigo`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `Dormitorio`
--
ALTER TABLE `Dormitorio`
  ADD CONSTRAINT `fk_Dormitorio_CasaRural1` FOREIGN KEY (`CasaRural_codigo`) REFERENCES `CasaRural` (`codigo`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `Paquete`
--
ALTER TABLE `Paquete`
  ADD CONSTRAINT `fk_Paquete_CasaRural1` FOREIGN KEY (`CasaRural_codigo`) REFERENCES `CasaRural` (`codigo`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  ADD CONSTRAINT `fk_Paquete_Reserva1` FOREIGN KEY (`Reserva_noReserva`) REFERENCES `Reserva` (`noReserva`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `Reserva`
--
ALTER TABLE `Reserva`
  ADD CONSTRAINT `fk_Reserva_Usuario1` FOREIGN KEY (`Usuario_cedula`) REFERENCES `Usuario` (`cedula`) ON DELETE NO ACTION ON UPDATE NO ACTION;

--
-- Filtros para la tabla `ReservaD`
--
ALTER TABLE `ReservaD`
  ADD CONSTRAINT `fk_ReservaD_Reserva1` FOREIGN KEY (`Reserva_noReserva`) REFERENCES `Reserva` (`noReserva`) ON DELETE NO ACTION ON UPDATE NO ACTION;
