# Testing

Aquí se adjuntará los test para app mobile, también un enlace a los test de la app web solicitados en el sprint 1 que fueron pasados al sprint 2.

## Test App Web - Franco

Se generó tres casos de testing para la aplicación web, a continuación se adjunta el link a la wiki del respectivo proyecto web, allí se encontrará los tests.

[Testing Web](https://github.com/Gym-App-ISPC/ISPC-practicas/wiki/Testing)

# Test App - Caro
// This sample code supports Appium Java client >=9
// https://github.com/appium/java-client
import io.appium.java_client.remote.options.BaseOptions;
import io.appium.java_client.android.AndroidDriver;
import java.net.URL;
import java.time.Duration;
import java.util.Arrays;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.*;

public class SampleTest {

  private AndroidDriver driver;

  @Before
  public void setUp() {
    var options = new BaseOptions()
      .amend("platformName", "android")
      .amend("appium:platformVersion", "13")
      .amend("appium:deviceName", "Pixel 4a API 33")
      .amend("appium:automationName", "UIAutomator2")
      .amend("appium:app", "/home/carolina/AndroidStudioProjects/ISPC-mobile/ISPC-Mobile/Apk/GymApp.apk")
      .amend("appium:avd", "Pixel_4a_API_33")
      .amend("appium:ensureWebviewsHavePages", true)
      .amend("appium:nativeWebScreenshot", true)
      .amend("appium:newCommandTimeout", 3600)
      .amend("appium:connectHardwareKeyboard", true);

    private URL getUrl() {
      try {
        return new URL("http://127.0.0.1:4723/wd/hub");
      } catch (MalformedURLException e) {
        e.printStackTrace();
      }
    }

    driver = new AndroidDriver(this.getUrl(), options);
  }

  @Test
  public void sampleTest() {

  }

  @After
  public void tearDown() {
    driver.quit();
  }
}

## Reporte de Bugs:
### Id GAB-1
**Título:** Registro crashea al enviar el form a pesar de que se ingresar datos inválidos en los campos.
**Descripción:** Crashea al ingresar datos inválidos y enviar el form de registro
**Repro:**
Precondiciones: Como ususario sin credenciales, en la vista de inicio de la app. sin estar logueado
1. Hacer click en registrar
2. Ingresar en el campo email 2 letras: "ff"
3. Ingresar una contraseña de 1 letra y 1 numero en el campo contraseña
4. Ingresar una contraseña de 1 letra y 1 numero en el confirmar contraseña
5. Hacer click en el botón "Registrarme"

**Resultado esperado:**
- No debería permitir enviar el form si los datos ingresados son inválidos
- Debería notificar ue la contraseña en inválida y por qué
- Si Falla el envío del form debería permitir volver a cargar los datos en el form
- No debería quedar cargando indefinidamente una vez que se envío el form con datos inválidos

**Resultado obtenido:** 
Se ingresa un dato inválido, el campo notifica que es inválido y al completar el resto de los campos y enviar, notifica que falló pero se cargando el modal por tiempo indeterminado y no deja volver a cargar los datos.}

Severidad: Alta

Ambiente: Testing. $a pixel $a API 33

Evidencia: ![BUG Registro datos inválidos](https://drive.google.com/file/d/13pVuuaY3nYU9V954q5XBC2SO8fADVCab/view?usp=sharing) 
![image](https://github.com/Gym-App-ISPC/ISPC-Mobile/assets/33405220/66b90bb8-fc65-473d-8c74-337b770a7842)

[video](https://drive.google.com/file/d/1nFpAQkpRy9CdMBdzBPoNz8J4sZb058X8/view?usp=sharing)


# ## [Otros bugs](https://docs.google.com/document/d/13e_Rq65SCt4E8JUaeNanqxoLJhIRVnTbvE02AZjr_B0/edit?usp=sharing)
