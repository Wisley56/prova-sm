# Atividade 2 da prova

- construção do receptor e transmissor do vídeo por RTP com jitter buffer.

## Comandos para compilar e executar o projeto

```
g++ receptor.cpp -o receptor.exe $(pkg-config --cflags --libs gstreamer-1.0)
g++ transmissor.cpp  -o transmissor.exe  $(pkg-config --cflags --libs gtk+-3.0 gstreamer-1.0)
```