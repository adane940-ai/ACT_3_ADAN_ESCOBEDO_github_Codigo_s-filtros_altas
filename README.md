# ACT_3_ADAN_ESCOBEDO_github_Codigo_s-filtros_altas
Codigo en MATLAB codigo creacion de eliminar altas¡
%% Diseño de Filtro Digital Pasa Bajos
clear; clc; close all;

% 1. Configuración de la señal
fs = 1000;              % Frecuencia de muestreo (Hz)
t = 0:1/fs:1-1/fs;      % Vector de tiempo (1 segundo)

% Señal: 10Hz (deseada) + 60Hz (interferencia) + Ruido Blanco
f1 = 10; 
f2 = 60;
clean_signal = sin(2*pi*f1*t);
noisy_signal = clean_signal + 0.5*sin(2*pi*f2*t) + 0.3*randn(size(t));

% 2. Diseño del Filtro Butterworth (IIR)
fc = 20;                % Frecuencia de corte (Hz)
order = 6;              % Orden del filtro
[b, a] = butter(order, fc/(fs/2), 'low'); % Normalización por Nyquist

% 3. Aplicación del filtro
filtered_signal = filter(b, a, noisy_signal);

% 4. Visualización de Resultados
figure('Name', 'Análisis de Filtrado Digital');

% Dominio del Tiempo
subplot(2,1,1);
plot(t, noisy_signal, 'Color', [0.7 0.7 0.7]); hold on;
plot(t, filtered_signal, 'r', 'LineWidth', 1.5);
title('Comparación en el Dominio del Tiempo');
xlabel('Tiempo (s)'); ylabel('Amplitud');
legend('Señal con Ruido', 'Señal Filtrada');
grid on;

% Dominio de la Frecuencia (Espectro de Magnitud)
subplot(2,1,2);
[H, f] = freqz(b, a, 1024, fs); % Respuesta en frecuencia del filtro
plot(f, abs(H), 'LineWidth', 2);
title('Respuesta en Frecuencia del Filtro (Magnitud)');
xlabel('Frecuencia (Hz)'); ylabel('|H(f)|');
xlim([0 100]); % Zoom en las frecuencias de interés
grid on;
