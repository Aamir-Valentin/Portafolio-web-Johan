---
title: Proyecto Yape para escritorio
type: Aplicación de escritorio
description: >-
  Construí una aplicación de escritorio tomando como referencia el
  funcionamiento y las principales características de la **[aplicación móvil
  Yape](https://www.yape.com.pe/)**, perteneciente al Banco de Crédito del Perú
  (BCP), con la finalidad de analizar y adaptar su comportamiento a un entorno
  de escritorio. El sistema implementa las funcionalidades esenciales de la
  aplicación original, entre las que destacan la **autenticación de usuarios**,
  el **envío y cobro de Yape**, la consulta del **historial de operaciones** y
  una **interfaz de inicio** que centraliza el acceso a los distintos módulos,
  facilitando la navegación y el uso de sus funcionalidades.


  En cuanto a su arquitectura, el sistema utiliza una API desarrollada en **Laravel**, encargada de gestionar la comunicación con la base de datos alojada en [Supabase](https://supabase.com/) y procesar las solicitudes mediante métodos HTTP, permitiendo el intercambio de información en formato JSON. Por otro lado, la interfaz de escritorio fue desarrollada utilizando **Java** mediante el gestor de proyectos Maven, incorporando diversas bibliotecas que complementan su funcionamiento: **Swing** para la construcción de las interfaces gráficas, **FlatLaf** para proporcionar una apariencia visual moderna, **Jackson** para la lectura y procesamiento de datos JSON y **Webcam Capture**, una biblioteca de código abierto que permite implementar el reconocimiento facial como mecanismo adicional de autenticación.
date: 2026-11-07
images:
  - /images/mockups/1.png
  - /images/mockups/2.png
---
