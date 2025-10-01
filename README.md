# calculadora-vue


en el servidor realizado en spring boot , Crear una carpeta llamada config y un archivo llamado "CorsConfig" pegar el siguiente codigo :

package com.daw.calculadora.config; // poner la ruta del paquete de su aplicacion calculadora en spring boot

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**") // Aplica a todos los endpoints

                // 1. ORIGEN: Asegúrate de que tu puerto de Vue esté aquí (ej. 5173 o 3000)
                .allowedOrigins("http://localhost:5173", "http://localhost:3000")

                // 2. MÉTODOS: Incluye POST y OPTIONS (necesario para el pre-flight request)
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")

                // 3. CABECERAS: Es crucial permitir todas las cabeceras
                .allowedHeaders("*");
    }
}


### Compile and Hot-Reload for Development

comando para poder levantar la aplicacion en modo desarrollo

```sh
npm run dev
```

### Compile and Minify for Production

comando para poder construir la aplicacion y desplegarla a producción 

```sh
npm run build
```
