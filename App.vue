<template>
  <div>
    <!-- Header -->
    <div class="header bg-gradient-success py-7 py-lg-8 pt-lg-9">
      <b-container>
        <div class="header-body text-center mb-7">
          <b-row class="justify-content-center">
            <b-col xl="5" lg="6" md="8" class="px-5">

            </b-col>
          </b-row>
        </div>
      </b-container>

    </div>
    <div class="container-fluid mt-5" style=" background-color: #0F0F0F; margin:auto !important;">
      <div class="row">
        <img src="./assets/newLOgo-white.png" alt="Company logo" style="     position: relative;
  margin: auto;   max-width: 800px;    padding: 65px; ">
      </div>

    </div>
    <b-container class="page-contet mt--8 pb-5">

      <b-row class="justify-content-center mt-5">
        <b-col>
          <b-card no-body class="bg-white border-0 mb-0 "
            style="background: linear-gradient(87deg, #0F0F0F 0px, #242424 100%)  !important">
            <b-card-header class="bg-transparent pb-5 ">
              <div class="text-muted text-center mt-2 mb-3">
                <h1 style="color:white;"> Invoice</h1>
              </div>
            </b-card-header>
            <b-card-body class="px-lg-5 py-lg-5">
              <b-form role="form">




                <div class="row">
                  <div class="col">
                    <div class="inst-input mt-3">
                      <p> Invoice No / رقم الفاتورة</p>
                      <input v-model="random_id" class="paid-input" placeholder="  " required />
                      <br>
                    </div>

                  </div>

                  <!-- <div class="col">
                    <div class="inst-input mt-3">
                      <p>Amount in $</p>
                      <input v-model="amount" class="paid-input" placeholder=" $ " required />
                      <br>
                    </div>

                  </div> -->
                </div>



                <div class="row mt-4">
                  <div class="col">
                    <p> Customer / اسم الزبون</p>
                    <input class="paid-input" v-model="client" placeholder="" required />

                  </div>

                  <div class="col">
                    <p>Email / الايميل </p>
                    <input class="paid-input" v-model="Email" placeholder=" " required />

                  </div>
                </div>
                <div class="row mt-4">
                  <div class="col">
                    <p> Phone No. / رقم الهاتف</p>
                    <input class="paid-input" v-model="phone" placeholder="" type="number" required />

                  </div>

                  <div class="col">
                    <p>Address / العنوان </p>
                    <input class="paid-input" v-model="address" placeholder=" " required />

                  </div>
                </div>


                <div class="row mt-4">
                  <div class="col">

                    <p>Date / التاريخ</p>
                    <input v-model="date" class="paid-input" type="date" id="birthday" name="birthday" />

                  </div>


                </div>
                <div class="row mt-4">
                  <div class="col">
                    <p> التفاصيل / details</p>
                    <textarea class="paid-input" v-model="arrayDetails"></textarea>

                  </div>
                  <div class="col">
                    <p>quantity / العدد</p>
                    <textarea class="paid-input" v-model="arrayunt" type="number" > </textarea>
                  </div>

                  <div class="col">
                    <p>سعر الوحدة / unit price</p>
                    <textarea class="paid-input" v-model="arrayprc" type="number" ></textarea>

                  </div>
                
                  <!-- <div class="col">
                    <p> الرقم / No. </p>
                    <textarea class="paid-input" v-model="arrayNo" type="number" ></textarea>

                  </div> -->
                  <div class="col-1 mt-5">
                    <button @click="addFruit" class="btn btn-danger" style="padding: 15px;">Add </button>
                  </div>


                </div>

                <!-- <div class="row mt-4">
                  <div class="col">


                    <p> No. / الرقم</p>


                    <div
                      style="padding: 0px; background-color: rgb(104, 33, 33); border: 1 px solid black; border-radius: 10px;">
                      <h6 v-for="(array, i) in array" :key="i">{{ array.No }}</h6>

                    </div>

                  </div>

                  <div class="col">

                    <p> Details / التفاصيل</p>

                    <div
                      style="padding: 0px; background-color: rgb(104, 33, 33); border: 1 px solid black; border-radius: 10px;">
                      <h6 v-for="(array, i) in array" :key="i">{{ array.Details }}</h6>

                    </div>


                  </div>

                  <div class="col">


                    <p>quantity / العدد</p>

                    <div
                      style="padding: 0px; background-color: rgb(104, 33, 33); border: 1 px solid black; border-radius: 10px;">
                      <h6 v-for="(array, i) in array" :key="i">{{ array.unt }}</h6>

                    </div>

                  </div>

                  <div class="col">

                    <p>Unit Price / سعر الوحدة</p>

                    <div style="padding: 14px; background-color: white; border: 1 px solid black; border-radius: 10px;">
                      <h6 v-for="(array, i) in array" :key="i">{{ array.prc }}</h6>
                    </div>


                  </div>



                </div> -->




                <table class="table table-borderless mt-5">
                    <thead style="font-size: 20px !important; font-weight: 800;">
                      <tr  id="tableSeen">
                        <th> الرقم<br> No.</th>
                        <th style="width: 37%;">التفاصيل <br> Details</th>
                        <th>الكمية <br> Quantity</th>
                        <th>سعر الوحدة <br> Unit Price</th>

                        <th> المبلغ<br> Amount</th>
                      </tr>
                    </thead>
                    <tbody>
                      <tr style="font-size: 17px !important;" id="tableSeen" >


                        <td scope="row" >
                          <pre v-for="(array, i) in array" :key="i" v-show="i>0">{{ i }}<button type="button" class="btn btn-link"  @click="deletee(i)" style="color: rgb(74, 74, 255); text-decoration: underline; cursor: pointer ; font-size: 15px; "> Delete</button></pre>
                        </td>
                        <td>
                          <pre v-for="(array, i) in array" :key="i">{{ array.Details }}</pre>
                        </td>

                        <td>
                          <pre v-for="(array, i) in array" :key="i">{{ array.unt }}</pre>
                        </td>
                        <td>
                          <pre v-for="(array, i) in array" :key="i">{{ array.prc }}</pre>
                        </td>
                        <td>
                          <pre style="" v-for="(array, i) in array" :key="i"
                            v-show="Number(array.unt) * Number(array.prc) > 0" > {{ (Number(array.unt) * Number(array.prc))}}  </pre>
                        </td>

                      </tr>

                    </tbody>

                  </table>



















                <div class="row mt-4">

                  <div class="col">
                    <p><b>Total Amount / مبلغ الفاتورة</b> </p>
                    <div
                      style="padding: 10px; background-color: white; border: 1 px solid black; border-radius: 10px; height: 79px;">

                      <h6 ><b>{{ sumArray(totalAmount) }}</b></h6>
                     
                    </div>


                  </div>
                  <div class="col">
                    <p> Paid Amount / المبلغ المدفوع</p>
                    <textarea class="paid-input" type="number"  v-model="payment" placeholder="  " required style="color:green; ">
                  <b></b>  </textarea>
                  </div>

                  <div class="col">
                    <p> Notes  /  الملاحظات</p>
                    <textarea class="paid-input" type="number"  v-model="Notes" placeholder="  " > </textarea>
                  </div>

                  <div class="col">
                    <p> payment due / المبلغ المتبقي</p>
                    <div
                      style="padding: 10px; background-color: white; border: 1 px solid black; border-radius: 10px; height: 79px; color:red;">

                      <h6> <b>{{ Number(sumArray(totalAmount)) - Number(payment) }}</b></h6>
                    </div>
                  </div>

                </div>













                <br />
                <b-row class="equations">


                </b-row>

                <button class="mt-4"
                  style=" border: 1px solid white; color:white; padding: 12px; background-color: transparent; border-radius: 15px;"
                  @click="print">Print</button>

            


              </b-form>

<!--------------------------------------------------------------------------------------------------------------------------------------------------------------------------->
              <v-html>

                <div id="printMe" class="row " style="padding: 15px;">
                  <div class="  receipt-main">
                    <div>
                      <div class="row bodyPrint" style="box-shadow: #ffff 0px 0px 0px 1000px inset !important">
                        <img src="./assets/almawada-06-06.png" alt="Company logo" style="max-width:100% ; ">

                      </div>
                    </div>

                    <br>

                    <div class="table-responsive " style="overflow-x: clip !important; padding: 15px;">


                      <div class="row">
                        <h4 style=" font-weight: 700; text-align: left;">Customer:</h4> &nbsp;&nbsp;&nbsp;
                        <h5
                          style="border-bottom:2.5px dotted lightgray;  text-align: start; width:57%; margin-bottom: 16px;">
                          {{ client }} </h5>
                        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

                        <h4 style=" font-weight: 700; text-align: left; ">Date:</h4> &nbsp;&nbsp;&nbsp;
                        <h5
                          style="border-bottom:2.5px dotted lightgray;   text-align: center; width:17%; margin-bottom: 16px;">
                          {{ date }} </h5>





                        <h4 style=" font-weight: 700; text-align: left; margin-top: 15px;">Address:</h4>
                        &nbsp;&nbsp;&nbsp;
                        <h5
                          style="border-bottom:2.5px dotted lightgray;  text-align: start; width:53%; margin-bottom: 17px;">
                          {{ address }} </h5>
                        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

                        <h4 style=" font-weight: 700; text-align: left; margin-top: 15px;">Invoice No.:</h4>
                        &nbsp;&nbsp;&nbsp;
                        <h5
                          style="border-bottom:2.5px dotted lightgray;   text-align: center; width:17%; margin-bottom: 17px;">
                          {{ this.random_id }} </h5>


                      </div>


                      <div class="row" style="margin-top: 1rem;">
                        <table class="table table-bordered" id="table">
                          <thead style="font-size: 15px !important; font-weight: 800;">
                            <tr class="tr-class" id="squares">
                              <th style="color: white;"> الرقم<br> No.</th>
                              <th style="width: 37%; color: white;">التفاصيل <br> Details</th>
                              <th style="color: white;">الكمية <br> Quantity</th>
                              <th style="color: white;">سعر الوحدة <br> Unit Price</th>

                              <th style="color: white;"> المبلغ<br> Amount</th>







                         
                            </tr>
                          </thead>
                          <tbody>
                            <tr style="font-size: 12px !important;" id="tdborder">


                              <td scope="row">
                                <pre v-for="(array, i) in array" :key="i"  v-show="i>0">{{ i}}</pre>
                              </td>

                              <td>
                                <pre v-for="(array, i) in array" :key="i">{{ array.Details }}</pre>
                              </td>

                              <td>
                                <pre v-for="(array, i) in array" :key="i">{{ array.unt }}</pre>
                              </td>
                              <td>
                                <pre v-for="(array, i) in array" :key="i">{{ array.prc }}</pre>
                              </td>
                              <td>
                                <pre style="" v-for="(array, i) in array" :key="i"
                                  v-show="Number(array.unt) * Number(array.prc) > 0"> {{ (Number(array.unt) * Number(array.prc)) }}  </pre>
                              </td>



                              <!-- Render "name" and "amount" properties -->




                            </tr>

                          </tbody>
                        </table>

                      </div>

                      <!-- <div class="row mt-3"
                        style=" background: #c31a1e54; border: 1px solid #e37a7a; border-radius: 12px; padding: 5px; -webkit-print-color-adjust:exact ;">
                        <h3> &nbsp;&nbsp;&nbsp;<b>Notes:</b></h3>&nbsp;&nbsp;&nbsp; <h4 style="border-bottom:2.5px dotted rgb(160, 160, 160);   text-align: start; width:80%; margin-bottom: 17px;">
                          {{ Notes }}
                        </h4>
                        
                      </div> -->









                      <div class="row" style="">
                        <div class="col-6 " style="text-align: left;">
                        <h4 style=" font-weight: 700; text-align: left;">Receipt Amount / مبلغ الفاتورة:
                        </h4> &nbsp;&nbsp;&nbsp;
                        <h1 
                          style=" text-align: start; ">
                          <b>{{ (sumArray(totalAmount)) }} </b>



                      
                        </h1>
                    
                      </div>

                      <div class="col-6 " style="text-align: right;">
                      <h4 >Notes  /  الملاحظات</h4>
                        <h5 >{{ Notes }}</h5>
                      
                      </div>



                      </div>












                        <div class="row" style=" padding: 5px; ">

                        <div class="col-6 " style="text-align: left;">
                          <h3>Payment Due / المبلغ المتبقي</h3>
                          <h3
                            style="border-bottom:2.5px dotted rgb(160, 160, 160);   text-align: right;  margin-bottom: 17px; width: 65%;">
                            <b>{{ Number(sumArray(totalAmount)) - Number(payment) }}</b>
                          </h3>
                        </div>




                        <div class="col-6 " style="text-align: right;">
                          <h3>Paid Amount / المبلغ المدفوع</h3>

                          <h3
                            style="border-bottom:2.5px dotted rgb(160, 160, 160); text-align: end; margin-bottom: 17px; width: 65%; float: right;">
                            <b>{{ payment }}</b>
                          </h3>
                        </div>

                      </div>


                      <div class="row justify-content-center " style="text-align: right; color: black;">
                        <div class="col" style="text-align: left;">
                          <h4> Sold will not be exchange or refund</h4>
                        </div>

                        <div class="col" style="text-align: right; color: #000000e8 ;">
                          <h4 id="ar"> البضاعة المباعة لا ترد ولا تبدل</h4>
                        </div>

                      </div>



                      <div class="row justify-content-center mt-3"
                        style="text-align: right; -webkit-print-color-adjust:exact ; ">
                        <div class="col-4" style="text-align: left;">
                          <h4
                            style="border: 1px solid #000000e8 ; border-radius: 12px; height: 85px; background: whitesmoke; padding: 25px;">
                            Signature .....................</h4>
                        </div>
                        <div class="col-4">
                        </div>
                        <div class="col-4" style="text-align: right;">
                          <!-- <h4
                            style="border: 1px solid #000000e8 ; border-radius: 12px; height: 85px; background: whitesmoke; padding: 25px; ">
                            For <img src="./assets/logo.png" style=" max-width: 80%;margin-top: -20px;" /></h4> -->
                        </div>

                      </div>



                      <div class="row justify-content-center mt-5">

                        <!-- <h4><b>Exporters and Distributers of Tires, Battries & Oils from China, Korea, Thailand & More </b></h4> -->
                      </div>

                      <div class="row " style=" border-radius: 16px; max-width: 100%;
    position: fixed;
    bottom: 24px;">
                       <img src="./assets/almawada-13-13.png" alt="Company logo" style="max-width:100%">  

                      </div>




                      <footer>


                      </footer>



                    </div>
                  </div>
                </div>


              </v-html>

            </b-card-body>
          </b-card>
        </b-col>

      </b-row>
    </b-container>
  </div>
</template>

<script>
import Vue from 'vue';

import VueHtmlToPaper from "vue-html-to-paper";




Vue.use(VueHtmlToPaper);


 
export default {
  el: '#app',
  data() {
    return {
      name: 'hi',
      payment: '',
      disabled: false,
      amount: '',

      date: '',
      client: '',
      lettersAmount: '',
      arrayDetails: '',
      arrayNo: '',
      arrayunt: '',
      arrayprc: '',
      array: [
        { Details: '', unt: '', prc: '' },

      ],


      price: '',

      due: '',
      manager: '',
      Notes: '',

      receiptNo: '',
      random_id: '',
      phone: '',
      address: '',
      Email: '',
      arrayunit: [],
      arraypric: [],
      gettot: '',
      totalAmount: [],


      globalOptions: {
        title: this.random_id,
        name: this.random_id,
        specs: [
          'fullscreen=yes',
          'titlebar=yes',
          'scrollbars=yes'
        ],
        styles: [
          'https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css',
          'https://unpkg.com/kidlat-css/css/kidlat.css'
        ],
        timeout: 1000,
        autoClose: true,
        windowTitle: this.random_id, // whatever's the window title of the opener
      },
      localLandScapeOptions: {
        styles: [
          'https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css',
          'https://unpkg.com/kidlat-css/css/kidlat.css',
          'public/landscape.css', // must be the path of your public folder
        ]
      }
    }
  },







  gotowhatsapp() {



    var url = "https://api.whatsapp.com/send?phone=9647505900823" + "&text="
      + "Receipt: " + this.random_id + this.print();

    window.open(url, this.random_id).focus();
  },

  // computed: {
  //  getResult() {
  //       // Add object item to array
  //      return this.addFruit();


  //     }
  // },
  computed: {
 

  },
  methods: {
    deletee(index){



// this.array.splice(this.array.indexOf(index),1);
this.array.splice(this.array.indexOf(index),1);
      this.totalAmount.splice(this.array.indexOf(index),1);


},
      sumArray(arr) {
   
     
        return arr.reduce((total, num) => total + num, 0);
     
      
    },

addFruit() {
   
     // Add object item to array
     this.array.push({  Details: this.arrayDetails, unt: this.arrayunt, prc: this.arrayprc });
     this.gettot = this.arrayunt * this.arrayprc;
     this.totalAmount.push(this.gettot);
      console.log(this.array, "total push:")


     this.arrayunt = '';
     this.arrayprc = '';
   
     this.arrayDetails = '';
   
   },


    print() {

      const prtHtml = document.getElementById('printMe').innerHTML;

      // Get all stylesheets HTML
      let stylesHtml = '';
      for (const node of [...document.querySelectorAll('link[rel="stylesheet"], style')]) {
        stylesHtml += node.outerHTML;
      }

      // Open the print window
      const WinPrint = window.open('', '', 'left=0,top=0,width=800,height=900,toolbar=0,scrollbars=0,status=0');

      WinPrint.document.write(`<!DOCTYPE html>
<html>
  <head>
    ${stylesHtml}
  </head>
  <body>
    ${prtHtml}
  </body>
</html>`);
      WinPrint.document.title = this.random_id;

      WinPrint.focus();
      // WinPrint.print(), setTimeout(2000);

      window.setTimeout(() => {
        WinPrint.focus(); WinPrint.print();
      }, 2000)

    },

  },


  mounted: function () {


    let random_id = Math.floor(1000 + Math.random() * 9000)
    console.log(random_id, 'fff');

    this.random_id = random_id;




    //       for(let i = 0; i < totQuantity.length; i++){
    //         this.result.push(totQuantity[i] * totPrice[i]);




  }

  // console.log(this.result,"rsult");



};

</script>


<style>
/* @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@500&display=swap'); */

/* @font-face {
  font-family: "myFirstFont";
  src: url("/src/ARBFONTS-SULTANI-BOLD.TTF");
}

@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300&display=swap'); */


@import url('https://fonts.googleapis.com/css2?family=Tajawal&display=swap');


* {
  /* font-family: 'Montserrat', sans-serif; */
  font-family: 'Tajawal', sans-serif !important;

}


input {
  font-size: 17px !important;
}

.header {
  /* background: linear-gradient(87deg, #172b4d 0, #1d2026 100%) !important;*/
  background-image: url('./assets/logo.png') !important;
  background-repeat: no-repeat;
  background-repeat: no-repeat !important;
  background-size: cover !important;
  height: max-content !important;
  background-position: bottom !important;
}

p {
  font-size: 15px !important;
  color: white;
}

td {
  font-size: 25px !important;

}

h5 {
  font-size: 25px !important;
}

.paid-input {
  width: 100%;
  padding: 15px;
  border-radius: 11px;
  border: none;
}

#printMe {
  display: none;
}

.table-responsive {
  background-image: url(assets/instagram.png);
  background-size: cover;
}

#app {

  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
td {
  border-collapse: none !important;
    ;
    border-spacing: 0px !important;
    ;
    border-radius: 0px !important;
    overflow: hidden !important;
    ;
    text-align: center !important;
    ;
    border: 1px solid #e37a7a !important;
    -webkit-print-color-adjust: exact;
}
.bodyPrint {
  background-image: url(assets/instagram.png);
  background-size: cover;
}
#tableSeen th{
  background: #dc3545 !important;
  color: white;
}
.table th, .table td {
    padding: 1px !important;}
    .table  #tableSeen {
      padding: 2rem !important;
    }
    .table  #tableSeen th{
      padding: 0.5rem !important;
    }

    #tableSeen pre{
      color: white !important;
    } 
@media screen,
print {
  pre{
    margin-bottom: 0.2rem !important;
  }

  .table-bordered {
    border-collapse: separate !important;
    ;
    border-spacing: 12px !important;
    ;
    border: none !important;
    border-radius: 12px !important;
    overflow: hidden !important;
    ;
    text-align: center !important;
    ;

  }

  #table {
    border-collapse: separate !important;
    ;
    border-spacing: 12px !important;
    ;
    border: none !important;
    border-radius: 12px !important;
    overflow: hidden !important;
    ;
    text-align: center !important;
    ;

  }


  .table-bordered thead th,
  .table-bordered thead td {
    border-bottom-width: 2px;
    background: #000000e8 !important;
    border-radius: 12px !important;
    border: 1px solid #000000e8 !important;
    -webkit-print-color-adjust: exact;

  }

  


  .table tbody tr td {
    font-size: 23px !important;
    border-width: 1px !important;
    border-style: solid !important;
    border-color: #000000e8 !important;
  }

  td {
    border-collapse: separate !important;
    ;
    border-spacing: 12px !important;
    ;
    border-radius: 12px !important;
    overflow: hidden !important;
    ;
    text-align: center !important;
    ;
    border: 1px solid #000000e8 !important;
    -webkit-print-color-adjust: exact;
  }
}

/* .table-bordered td,
.table-bordered th {
  border: 1px solid #000000 !important;
} */

/* table thead {
  vertical-align: bottom;
  padding: 0px !important;
  border-bottom: 2px solid #dee2e6;
} */

.receipt-main {
  background: #ffffff none repeat scroll 0 0;

  border-top: 12px solid #000000;
  /* margin-top: 50px;
			margin-bottom: 50px;
			padding: 40px 30px !important; */
  position: relative;
  box-shadow: 0 1px 21px #acacac;
  color: #333333;

}

pre {
  white-space: pre-wrap;
  border: none !important;
  font-size: 23px !important;
}

footer {
  position: fixed;
  bottom: 0;
  padding: 5px;
  background: #333333;
  width: 100%;
}
</style>