This module contains general purpose utilities.
To be able to use this module add to build.gradle of your project:
<pre><code>
allprojects {
    repositories {
        google()
        jcenter()
        <b>maven {
            url 'https://dl.bintray.com/zarik5/ing-software/'
        }</b>
    }
}
</code></pre>
Then add this to build.gradle of your module:
<pre><code>
android {
    ...

    <b>compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }</b>
}
dependencies {
    ...

    <b>api project(':common')</b>
}
</code></pre>
## Classes
* [[Ticket]]
* [[Reflect]]
* [[Ref]]
* [[CompPair]]
* [[Podium]]
## Enum
* [[TicketError]]