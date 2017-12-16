This module contains general purpose utilities.  
To be able to use this module add to build.gradle of your project:
<pre><code>allprojects {
    repositories {
        ...

        <b>maven {
            url 'https://dl.bintray.com/zarik5/ing-software/'
        }</b>
    }
}
</code></pre>
Then add this to build.gradle of your module:
<pre><code>android {
    ...

    <b>compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }</b>
}
dependencies {
    ...

    <b>implementation project(':common')</b>
}
</code></pre>
**Note: This module adds [this library](https://github.com/aNNiMON/Lightweight-Stream-API) as a polyfill for Java 8 streams.**

## Classes
* [[Ticket]]
* [[Reflect]]
* [[Ref]]
* [[CompPair]]
* [[Podium]]
## Enum
* [[TicketError]]