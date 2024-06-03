# Testing

Aquí se adjuntará los test para app mobile, también un enlace a los test de la app web solicitados en el sprint 1 que fueron pasados al sprint 2.

## Test App Web

Se generó tres casos de testing para la aplicación web, a continuación se adjunta el link a la wiki del respectivo proyecto web, allí se encontrará los tests.

[Testing Web](https://github.com/Gym-App-ISPC/ISPC-practicas/wiki/Testing)

# Test App

Sessión exploratorio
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


</div></div></div></div></div></div></div></div><div class="_session-code-box_b7f25" style="box-sizing: border-box; margin-top: 1em; color: rgba(0, 0, 0, 0.85); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ant-card ant-card-bordered" style="box-sizing: border-box; margin: 0px; padding: 0px; color: rgba(0, 0, 0, 0.85); font-size: 12px; font-variant: tabular-nums; line-height: 1.5715; list-style: none; font-feature-settings: &quot;tnum&quot;; position: relative; background: rgb(255, 255, 255); border-radius: 2px; border: 1px solid rgb(240, 240, 240); height: 1024px;"><div class="ant-card-head" style="box-sizing: border-box; min-height: 48px; margin-bottom: -1px; padding: 0px 12px; color: rgba(0, 0, 0, 0.85); font-weight: 500; font-size: 14px; background: transparent; border-bottom: 1px solid rgb(240, 240, 240); border-radius: 2px 2px 0px 0px; max-height: 48px;"><div class="ant-card-head-wrapper" style="box-sizing: border-box; display: flex; align-items: center; max-height: 48px;"><div class="ant-card-head-title" style="box-sizing: border-box; display: inline-block; flex: 1 1 0%; padding: 16px 0px; overflow: hidden; white-space: nowrap; text-overflow: ellipsis;"><span style="box-sizing: border-box;"><span role="img" aria-label="code" class="anticon anticon-code" style="box-sizing: border-box; display: inline-flex; color: inherit; font-style: normal; line-height: 0; text-align: center; text-transform: none; vertical-align: -0.125em; text-rendering: optimizelegibility; -webkit-font-smoothing: antialiased; align-items: center;"><svg viewBox="64 64 896 896" focusable="false" data-icon="code" width="1em" height="1em" fill="currentColor" aria-hidden="true"><path d="M516 673c0 4.4 3.4 8 7.5 8h185c4.1 0 7.5-3.6 7.5-8v-48c0-4.4-3.4-8-7.5-8h-185c-4.1 0-7.5 3.6-7.5 8v48zm-194.9 6.1l192-161c3.8-3.2 3.8-9.1 0-12.3l-192-160.9A7.95 7.95 0 00308 351v62.7c0 2.4 1 4.6 2.9 6.1L420.7 512l-109.8 92.2a8.1 8.1 0 00-2.9 6.1V673c0 6.8 7.9 10.5 13.1 6.1zM880 112H144c-17.7 0-32 14.3-32 32v736c0 17.7 14.3 32 32 32h736c17.7 0 32-14.3 32-32V144c0-17.7-14.3-32-32-32zm-40 728H184V184h656v656z"></path></svg></span><span> </span>Start this Kind of Session with Code</span></div><div class="ant-card-extra" style="box-sizing: border-box; margin-left: auto; padding: 16px 0px; color: rgba(0, 0, 0, 0.85); font-weight: 400; font-size: 12px;"><div class="ant-space ant-space-horizontal ant-space-align-center" style="box-sizing: border-box; display: inline-flex; align-items: center; gap: 16px;"><div class="ant-space-item" style="box-sizing: border-box;"><button type="button" class="ant-btn ant-btn-default ant-btn-icon-only" style="box-sizing: border-box; touch-action: manipulation; margin: 0px; color: rgba(0, 0, 0, 0.85); font-size: 14px; font-family: inherit; line-height: 1.5715; overflow: visible; text-transform: none; appearance: button; position: relative; display: inline-block; font-weight: 400; white-space: nowrap; text-align: center; box-shadow: rgba(0, 0, 0, 0.016) 0px 2px 0px; cursor: pointer; transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1) 0s; user-select: none; height: 32px; padding: 4px 0px; border-radius: 2px; border: 1px solid rgb(217, 217, 217); background: rgb(255, 255, 255); outline: 0px; width: 32px; vertical-align: -3px;"><span role="img" aria-label="copy" class="anticon anticon-copy" style="box-sizing: border-box; display: flex; color: inherit; font-style: normal; line-height: 1; text-align: center; text-transform: none; vertical-align: -0.125em; text-rendering: optimizelegibility; -webkit-font-smoothing: antialiased; align-items: center; font-size: 14px; justify-content: center; transition: margin-left 0.3s cubic-bezier(0.645, 0.045, 0.355, 1) 0s;"><svg viewBox="64 64 896 896" focusable="false" data-icon="copy" width="1em" height="1em" fill="currentColor" aria-hidden="true"><path d="M832 64H296c-4.4 0-8 3.6-8 8v56c0 4.4 3.6 8 8 8h496v688c0 4.4 3.6 8 8 8h56c4.4 0 8-3.6 8-8V96c0-17.7-14.3-32-32-32zM704 192H192c-17.7 0-32 14.3-32 32v530.7c0 8.5 3.4 16.6 9.4 22.6l173.3 173.3c2.2 2.2 4.7 4 7.4 5.5v1.9h4.2c3.5 1.3 7.2 2 11 2H704c17.7 0 32-14.3 32-32V224c0-17.7-14.3-32-32-32zM350 856.2L263.9 770H350v86.2zM664 888H414V746c0-22.1-17.9-40-40-40H232V264h432v624z"></path></svg></span></button></div><div class="ant-space-item" style="box-sizing: border-box;"><div class="ant-select _framework-dropdown_b7f25 ant-select-single ant-select-show-arrow" style="box-sizing: border-box; margin: 0px; padding: 0px; color: rgba(0, 0, 0, 0.85); font-size: 12px; font-variant: tabular-nums; line-height: 1.5715; list-style: none; font-feature-settings: &quot;tnum&quot;; position: relative; display: inline-block; cursor: pointer; width: 150px;"><div class="ant-select-selector" style="box-sizing: border-box; display: flex; width: 150px; height: 32px; padding: 0px 11px; position: relative; background-color: rgb(255, 255, 255); border: 1px solid rgb(217, 217, 217); border-radius: 2px; transition: all 0.3s cubic-bezier(0.645, 0.045, 0.355, 1) 0s;"><span class="ant-select-selection-search" style="box-sizing: border-box; position: absolute; inset: 0px 23px 0px 11px;"><input type="search" autocomplete="off" class="ant-select-selection-search-input" role="combobox" aria-haspopup="listbox" aria-owns="rc_select_6_list" aria-autocomplete="list" aria-controls="rc_select_6_list" aria-activedescendant="rc_select_6_list_0" readonly="" unselectable="on" value="" id="rc_select_6" style="box-sizing: border-box; margin: 0px; color: inherit; font-size: inherit; font-family: inherit; line-height: inherit; overflow: visible; outline-offset: -2px; appearance: none; touch-action: manipulation; width: 114px; cursor: pointer; height: 30px; padding: 0px; background: transparent; border: none; outline: none; opacity: 0;"></span><span class="ant-select-selection-item" title="Java - JUnit4" style="box-sizing: border-box; flex: 1 1 0%; overflow: hidden; font-weight: 400; white-space: nowrap; text-overflow: ellipsis; padding: 0px 15px 0px 0px; line-height: 30px; transition: all 0.3s ease 0s, visibility 0s ease 0s; position: relative; user-select: none;">Java - JUnit4</span></div><span class="ant-select-arrow" unselectable="on" aria-hidden="true" style="box-sizing: border-box; font-style: normal; text-transform: none; vertical-align: -0.125em; text-rendering: optimizelegibility; -webkit-font-smoothing: antialiased; position: absolute; top: 16px; right: 11px; display: flex; align-items: center; height: 12px; margin-top: -6px; color: rgba(0, 0, 0, 0.25); font-size: 12px; line-height: 1; text-align: center; pointer-events: none; user-select: none;"><span role="img" aria-label="down" class="anticon anticon-down ant-select-suffix" style="box-sizing: border-box; display: inline-flex; color: inherit; font-style: normal; line-height: 1; text-align: center; text-transform: none; vertical-align: top; text-rendering: optimizelegibility; -webkit-font-smoothing: antialiased; align-items: center; transition: transform 0.3s ease 0s;"><svg viewBox="64 64 896 896" focusable="false" data-icon="down" width="1em" height="1em" fill="currentColor" aria-hidden="true"><path d="M884 256h-75c-5.1 0-9.9 2.5-12.9 6.6L512 654.2 227.9 262.6c-3-4.1-7.8-6.6-12.9-6.6h-75c-6.5 0-10.3 7.4-6.5 12.7l352.6 486.1c12.8 17.6 39 17.6 51.7 0l352.6-486.1c3.9-5.3.1-12.7-6.4-12.7z"></path></svg></span></span></div></div></div></div></div></div><div class="ant-card-body" style="box-sizing: border-box; padding: 12px; height: calc(100% - 48px); overflow: scroll;"><pre class="_recorded-code_b7f25" style="box-sizing: border-box; font-size: 1em; font-family: SFMono-Regular, Consolas, &quot;Liberation Mono&quot;, Menlo, Courier, monospace; margin: 0px; overflow: auto; height: 936px; white-space: pre-wrap; word-break: break-word;"><code style="box-sizing: border-box; font-size: 1em; font-family: SFMono-Regular, Consolas, &quot;Liberation Mono&quot;, Menlo, Courier, monospace;"><span class="hljs-comment" style="box-sizing: border-box; color: rgb(140, 140, 140); font-style: italic;">// This sample code supports Appium Java client &gt;=9</span>
<span class="hljs-comment" style="box-sizing: border-box; color: rgb(140, 140, 140); font-style: italic;">// https://github.com/appium/java-client</span>
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> io.appium.java_client.remote.options.BaseOptions;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> io.appium.java_client.android.AndroidDriver;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> java.net.URL;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> java.time.Duration;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> java.util.Arrays;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> org.junit.After;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> org.junit.Before;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> org.junit.Test;
<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">import</span> org.openqa.selenium.*;

<span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">class</span> <span class="hljs-title class_" style="box-sizing: border-box; font-weight: 400; color: rgb(0, 0, 0);">SampleTest</span> {

  <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">private</span> AndroidDriver driver;

  <span class="hljs-meta" style="box-sizing: border-box; color: rgb(158, 136, 13);">@Before</span>
  <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">void</span> <span class="hljs-title function_" style="box-sizing: border-box; font-weight: 400; color: rgb(122, 122, 67);">setUp</span><span class="hljs-params" style="box-sizing: border-box;">()</span> {
    <span class="hljs-type" style="box-sizing: border-box; color: rgb(0, 51, 179);">var</span> <span class="hljs-variable" style="box-sizing: border-box;">options</span> <span class="hljs-operator" style="box-sizing: border-box;">=</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">new</span> <span class="hljs-title class_" style="box-sizing: border-box; font-weight: 400; color: rgb(0, 0, 0);">BaseOptions</span>()
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"platformName"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"android"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:platformVersion"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"13"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:deviceName"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"Pixel 4a API 33"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:automationName"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"UIAutomator2"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:app"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"/home/carolina/AndroidStudioProjects/ISPC-mobile/ISPC-Mobile/Apk/GymApp.apk"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:avd"</span>, <span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"Pixel_4a_API_33"</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:ensureWebviewsHavePages"</span>, <span class="hljs-literal" style="box-sizing: border-box; color: rgb(0, 51, 179);">true</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:nativeWebScreenshot"</span>, <span class="hljs-literal" style="box-sizing: border-box; color: rgb(0, 51, 179);">true</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:newCommandTimeout"</span>, <span class="hljs-number" style="box-sizing: border-box; color: rgb(23, 80, 235);">3600</span>)
      .amend(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"appium:connectHardwareKeyboard"</span>, <span class="hljs-literal" style="box-sizing: border-box; color: rgb(0, 51, 179);">true</span>);

    <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">private</span> URL <span class="hljs-title function_" style="box-sizing: border-box; font-weight: 400; color: rgb(122, 122, 67);">getUrl</span><span class="hljs-params" style="box-sizing: border-box;">()</span> {
      <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">try</span> {
        <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">return</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">new</span> <span class="hljs-title class_" style="box-sizing: border-box; font-weight: 400; color: rgb(0, 0, 0);">URL</span>(<span class="hljs-string" style="box-sizing: border-box; color: rgb(6, 125, 23);">"http://127.0.0.1:4723/wd/hub"</span>);
      } <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">catch</span> (MalformedURLException e) {
        e.printStackTrace();
      }
    }

    driver = <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">new</span> <span class="hljs-title class_" style="box-sizing: border-box; font-weight: 400; color: rgb(0, 0, 0);">AndroidDriver</span>(<span class="hljs-built_in" style="box-sizing: border-box; color: rgb(0, 51, 179);">this</span>.getUrl(), options);
  }

  <span class="hljs-meta" style="box-sizing: border-box; color: rgb(158, 136, 13);">@Test</span>
  <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">void</span> <span class="hljs-title function_" style="box-sizing: border-box; font-weight: 400; color: rgb(122, 122, 67);">sampleTest</span><span class="hljs-params" style="box-sizing: border-box;">()</span> {

  }

  <span class="hljs-meta" style="box-sizing: border-box; color: rgb(158, 136, 13);">@After</span>
  <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">public</span> <span class="hljs-keyword" style="box-sizing: border-box; color: rgb(0, 51, 179);">void</span> <span class="hljs-title function_" style="box-sizing: border-box; font-weight: 400; color: rgb(122, 122, 67);">tearDown</span><span class="hljs-params" style="box-sizing: border-box;">()</span> {
    driver.quit();
  }
}</code></pre></div></div></div>�

Precondiciones: Como ususario sin credenciales, en la vista de inicio de la app. sin estar logueado
1. Hacer click en registrar
2. Ingresar en el campo email 2 letras: "ff"
3. Ingresar una contraseña de 1 letra y 1 numero en el campo contraseña
4. Ingresar una contraseña de 1 letra y 1 numero en el confirmar contraseña
5. Hacer click en el botón "Registrarme"

