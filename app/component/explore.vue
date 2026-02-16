<template>
    <div class="container mt-5" data-aos="fade">
        <h1 data-aos="fade-up" data-aos-delay="150" class="display-5" style="font-weight: 400;">Explore Chicago</h1>
        <div class="row mt-lg-5 mt-4 g-4">
            <div class="col-lg-4 col-md-6" v-for="(list,index) in explore_list" data-aos="fade-up" :data-aos-delay="index*150">
                <div class="border rounded-4">
                    <div class="p-3">
                        <img loading="lazy" class="w-100 rounded-4 h-100" style="aspect-ratio: 3/2;" :src="`/img/${list.id}.png`" alt=""/>
                    </div>
                    <div class="p-3">
                        <h5>Presidential Towers</h5>
                        <p>2 Bedroom Villa for Ront in Al Barsha, Studio, Al Barsha, Al Barsha.</p>
                        <div class="d-flex justify-content-between align-items-center">
                            <h6 class="m-0 fw-bold">$9,575</h6>
                            <button class="btn fw-bold btn-outline-dark rounded-4 border">View More</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
    const explore_list = [
        {
            id:"explore-1"
        },
        {
            id:"explore-2"
        },
        {
            id:"explore-3"
        },
    ]
</script>