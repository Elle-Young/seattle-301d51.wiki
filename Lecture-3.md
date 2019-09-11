app.js 

# filter horns

Image.prototype.render = funtction (){
//make a div
  let $templateClone = $('<div></div>');
//fill that div with the html of the photo template. 

  $templateClone.html($('#photo-template').html());
  $templateClone.find('h2').text(this.title);
  $templateClone.find('img').attr('src', this.image_url);
  //same for the <p> tag
  $templateClone.attr('class', this.keyword); //yes this is a css class!
}

const populateFilter = () => {
  let filterKeywords = [];
  allImages.foreach(image => {
    if(!filterKeywords.includes(image.keyword)){
      filterKeywords.push(image.keyword);
    }

})
//sort alphabetically
filterKeywords.sort();
filterKeywords.forEach(keyword => {
  let ootionTag= `<option value="${keyword}"</option>`
  $('select').append(optionTag);
  });
}

const handleFilter = () => {
  $('select').on('change', function() {
    //find the value of the thing that was changed
    let selected = $(this).val();

    //as long as it wasn't default 
    if(selected !== 'default'){
      $('div').hide();
      $(`div.${selected}`).fadeIn();
      }
    })
}