<script>
    // CSS
    import normalize from './css/normalize.css';
    import postmedia from './css/postmedia.css';
    import colours from './css/colors.css';
    import fonts from './css/fonts.css';
    import css from './css/main.css';

    // IMAGES
    import mhw from '/images/mhw.jpg';
    import normal from '/images/normal.jpg';

    // SET CHART HEIGH & URL HERE...
    const chartId01 = '5258140';
    const chartId02 = '5258446';
    const chartHeight = '375px';
    const fullWidthId = '25071549'
    const fullWidthHeight = '300px';
</script>

<!-- MARKUP -->
<header>
    <h1>MARINE HEATWAVES, EXPLAINED</h1>
    <p class="subhead">A marine heatwave is a period of unusually high ocean temperatures defined by its length and intensity.</p>
</header>

<!-- SIDE-BY-SIDE -->
<div class="graphic-container">
    <div class="img-div">
        <p>Strong winds and cloud cover limit heating from the sun, allowing for more evaporation. This makes it easier for <span class="bold blue-05">cooler deep water</span> to mix with warmer surface water, keeping temperatures even.</p>
        <img src={normal} alt="data visualization"/>
    </div>
        <div class="img-div">
            <p>The sun heats a <span class="bold red-02">thin top layer</span> of sea water more easily due to weak winds, less cloud cover and less evaporation. This limits the mixing of <span class="bold blue-05">cooler deep water</span> with <span class="bold orange-05">warmer water</span> closer to the surface.</p>
        <img src={mhw} alt="data visualization"/>
    </div>
</div>

<footer>
    <p class="source">Source:
        <a href="https://climateadapt.ucsd.edu/faq-californias-marine-heatwaves/" target="_blank">Center for Climate Change Impacts and Adaptation</a>
    </p>
</footer>

<!-- CSS -->
<style>
    /* STEPS */
    section {
        position: relative;
    }
    header .subhead {
        font-family: 'Shift-Book' !important;
        font-size: 1.2rem;
    }
    .blue-05 {
        color: var(--blue05);
    }
    .red-02 {
        color: var(--red02);
    }
    .orange-05 {
        color: var(--orange05);
    }
</style>