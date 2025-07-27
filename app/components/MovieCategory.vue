<template>
  <section class="space-y-10">
    <MovieCardCategory
      titleHighlight="Phim Hàn"
      titleRest="Quốc mới"
      colorClass="text-[#B9B9D9]"
      :movies="koreaMovies"
    />
    <MovieCardCategory
      titleHighlight="Phim Trung"
      titleRest="Quốc mới"
      colorClass="text-[#E9D99A]"
      :movies="chinaMovies"
    />
    <MovieCardCategory
      titleHighlight="Phim US-UK"
      titleRest="mới"
      colorClass="text-[#D9B9D9]"
      :movies="usukMovies"
    />
  </section>
</template>
<script setup>
import MovieCardCategory from "./MovieCardCategory.vue";

const koreaMovies = [
  {
    badge1: "PD. 1",
    alt: "Poster of Bạn Gái Tôi Trở Thành Con Trai Rồi",
    img: "https://storage.googleapis.com/a1aa/image/68149f89-479c-4f59-5748-b0327334d114.jpg",
    title: "Bạn Gái Tôi Trở Thành Con Trai Rồi!",
    subtitle: "My Girlfriend is the Man!",
  },
  {
    badge1: "PD. 2",
    alt: "Poster of Phê Phẩm",
    img: "https://storage.googleapis.com/a1aa/image/a36bb40f-a022-4613-abcc-0d667cd9723d.jpg",
    title: "Phê Phẩm",
    subtitle: "The Defects",
  },
  {
    badge1: "PD. 10",
    badge2: "TM. 7",
    alt: "Poster of Ngưu Lang Chức Nữ",
    img: "https://storage.googleapis.com/a1aa/image/b1e6ad75-fd3d-4367-1e66-44a3ebc17787.jpg",
    title: "Ngưu Lang Chức Nữ",
    subtitle: "Head Over Heels",
  },
  {
    badge1: "PD. 12",
    badge2: "TM. 12",
    alt: "Poster of Tôi Đã Cướp Mất Đêm Đầu Tiên Của",
    img: "https://storage.googleapis.com/a1aa/image/cfbf347a-9a35-4ded-7479-04462338569a.jpg",
    title: "Tôi Đã Cướp Mất Đêm Đầu Tiên Của...",
    subtitle: "The First Night with the Duke",
  },
  {
    badge1: "PD. 8",
    alt: "Poster of Muộn Còn Hơn Ế",
    img: "https://storage.googleapis.com/a1aa/image/03811cf4-8585-461c-244c-c5c8dac526a2.jpg",
    title: "Muộn Còn Hơn Ế",
    subtitle: "Better Late Than Single",
  },
];

const chinaMovies = [
  {
    badge1: "PD. 13",
    alt: "Poster of Nghịch Ái",
    img: "https://storage.googleapis.com/a1aa/image/71125a20-9257-4f5a-bdc3-715214548fe4.jpg",
    title: "Nghịch Ái",
    subtitle: "Revenged Love",
  },
  {
    badge1: "PD. 26",
    badge2: "TM. 26",
    alt: "Poster of Triều Tuyệt Lực",
    img: "https://storage.googleapis.com/a1aa/image/e2c84c67-bd27-4413-f381-4638f9ddb78f.jpg",
    title: "Triều Tuyệt Lực",
    subtitle: "Coroner's Diary",
  },
  {
    badge1: "PD. 16",
    badge2: "TM. 13",
    alt: "Poster of Anh Đào Hổ Phách",
    img: "https://storage.googleapis.com/a1aa/image/2b0a6336-dd4d-4fdb-7179-50b07ae56b56.jpg",
    title: "Anh Đào Hổ Phách",
    subtitle: "Our Generation",
  },
  {
    badge1: "PD. 23",
    alt: "Poster of Cuộc Chiến Chống Ma Túy",
    img: "https://storage.googleapis.com/a1aa/image/ca9d23c6-bb6a-46a5-1c0c-93cf0e76611e.jpg",
    title: "Cuộc Chiến Chống Ma Túy",
    subtitle: "The Narcotic Operation",
  },
  {
    badge1: "PD. 16",
    alt: "Poster of Phương Trình Tình Yêu",
    img: "https://storage.googleapis.com/a1aa/image/0e25fb64-2eee-4b7d-b51b-cc78c9171739.jpg",
    title: "Phương Trình Tình Yêu",
    subtitle: "Love Formula",
  },
];

const usukMovies = [
  {
    badge1: "PD. 3",
    alt: "Poster of Mùa Hè Thiên Đường",
    img: "https://storage.googleapis.com/a1aa/image/63bebb81-064b-4ed2-bbc8-81a95f0d7536.jpg",
    title: "Mùa Hè Thiên Đường",
    subtitle: "The Summer I Turned Pretty",
  },
  {
    badge1: "PD. 2",
    alt: "Poster of Acapulco",
    img: "https://storage.googleapis.com/a1aa/image/ebd9f2bb-bb23-49c0-4b49-4162663a0c5a.jpg",
    title: "Acapulco",
    subtitle: "Acapulco",
  },
  {
    badge1: "PD. 6",
    alt: "Poster of Kén Chồng Quý Tộc",
    img: "https://storage.googleapis.com/a1aa/image/70931fed-f81a-4bb8-32ae-dd52bcdb0a9c.jpg",
    title: "Kén Chồng Quý Tộc",
    subtitle: "The Buccaneers",
  },
  {
    badge1: "PD. 10",
    alt: "Poster of Golf Thủ Kỳ Tài",
    img: "https://storage.googleapis.com/a1aa/image/c9e6253f-9a41-40b9-3dab-f5bca96cdaee.jpg",
    title: "Golf Thủ Kỳ Tài",
    subtitle: "Stick",
  },
  {
    badge1: "PD. 6",
    alt: "Poster of Hồi Sinh",
    img: "https://storage.googleapis.com/a1aa/image/d1856a0c-3019-4d7b-053b-326a423819eb.jpg",
    title: "Hồi Sinh",
    subtitle: "Revival",
  },
];
</script>
