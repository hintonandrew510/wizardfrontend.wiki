<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity3">
<head>
<meta charset="utf-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<title>(4 of 24) Client Objectives</title>
<meta name="description" content="">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="all,follow">
<script>
const map = new Map();
map.set('introduceNewDepartmentLabel', 'Introduce New Department/Products/Services');
map.set('featureSpecificProductsLabel', 'Feature Specific Products/Services');
map.set('callAttentiontoBrandsPrivateLabelsCarriedLabel', 'Call Attention to Brands/Private Labels Carried');
map.set('promoteOffPriceItemsServicesLabel', 'Promote Off-price Items/Services');


map.set('utilizeCoopVendorDollarsLabel', 'Utilize Co-op/Vendor Dollars');
map.set('retainCurrentConsumersLabel', 'Retain/Recapture Consumers');

map.set('increaseCustomerVisitsLabel', 'Increase Frequency of Customer Visits');
map.set('increaseTrafficLeadCallsLabel', 'Grow New Traffic/Lead Calls');
map.set('expandTargetConsumersLabel', 'Expand Target Consumers (by age, sex, geography)');
map.set('changeConsumerAttitudesLabel', 'Change Consumer Attitudes');
map.set('makePromotionalEventsStrongerLabel', 'Make Promotional Events Stronger');
map.set('increaseDigitalMobileOnlineResponseLabel', 'Develop Digital/Mobile/Social Strategies');
map.set('developDatabaseMarketingLabel', 'Develop Database Marketing (Email and Text)');
map.set('initiateCauseMarketingProgramLabel', 'Initiate Cause Marketing Programs');
map.set('developSpeciallyStagedEventLabel', 'Develop Specially Staged Events');
map.set('maintainMarketDominanceLabel', 'Maintain Market Dominance');
map.set('improveBusinessNameBrandLabel', 'Elevate Business Brand/Image');
map.set('establishorReestablishBusinessImageLabel', 'Improve Reputation and Listing Management');
map.set('createPentUpDemandLabel', 'Enhance Website (Mobile, Response, SEO, SEM)');
map.set('increaseMarketShareLabel', 'Increase Market Share');
map.set('otherLabel', 'Other:');






function addLabel(key) {
    if (map.has(key)) {
        var keyvalue = map.get(key);
        document.getElementById(key).innerHTML = keyvalue;
    } else {
        document.getElementById(key).innerHTML = key;
    }

}
</script>
<!-- Bootstrap CSS-->

<!-- Bootstrap CSS-->
<link rel="stylesheet"
	href="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/css/bootstrap.min.css"
	integrity="sha384-GJzZqFGwb1QTTN6wy59ffF1BuGJpLSa9DkKMp0DgiMDm4iYMj70gZWKYbI706tWS"
	crossorigin="anonymous" />
<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css" />
<script src="js/ClientObjectivesOnePageControl.js">
</script>
<!-- Favicon-->
<link rel="shortcut icon" href="./img/icon.png">
<style>
.bold-text {
  font-weight: bold;
}
</style>
<script>
    function 
</script>
</head>
<body>


	<!-- Begin page content -->
	<!--- start header container -->

	<div id="headerId"></div>
	<div class="container" style="padding-top: 1%;">

		<div>
			<form method="post" action="saveClientObjectivesOnePage" autocomplete="off">
				<fieldset>
					<legend>
						(4 of 24) Client Objectives - <span>zzz</span>
					</legend>

					<fieldset>
						<legend>PRODUCT / SERVICE</legend>
						<div class="form-group">

							<div class="checkbox">
								<label>
									
									<span id="introduceNewDepartmentLabel" class="bold-text">
									<script>
									addLabel("introduceNewDepartmentLabel");
									</script>
									
									</span>
									</label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="featureSpecificProductsLabel">
									<script>
									addLabel("featureSpecificProductsLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="callAttentiontoBrandsPrivateLabelsCarriedLabel">
									<script>
									addLabel("callAttentiontoBrandsPrivateLabelsCarriedLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="promoteOffPriceItemsServicesLabel">
									<script>
									addLabel("promoteOffPriceItemsServicesLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="utilizeCoopVendorDollarsLabel">
									<script>
									addLabel("utilizeCoopVendorDollarsLabel");
									</script>
									
									</span></label>
							</div>

						</div>

					</fieldset>

					<fieldset>
						<legend>CONSUMER</legend>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="retainCurrentConsumersLabel">
									<script>
									addLabel("retainCurrentConsumersLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="increaseCustomerVisitsLabel">
									<script>
									addLabel("increaseCustomerVisitsLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="increaseTrafficLeadCallsLabel">
									<script>
									addLabel("increaseTrafficLeadCallsLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="expandTargetConsumersLabel">
									<script>
									addLabel("expandTargetConsumersLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="changeConsumerAttitudesLabel">
									<script>
									addLabel("changeConsumerAttitudesLabel");
									</script>
									
									</span></label>
							</div>

						</div>

					</fieldset>


					<fieldset>
						<legend>PROMOTION</legend>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="makePromotionalEventsStrongerLabel">
									<script>
									addLabel("makePromotionalEventsStrongerLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="increaseDigitalMobileOnlineResponseLabel">
									<script>
									addLabel("increaseDigitalMobileOnlineResponseLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label>
									<span id="developDatabaseMarketingLabel">
									<script>
									addLabel("developDatabaseMarketingLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="initiateCauseMarketingProgram"
									type="checkbox">
									<span id="initiateCauseMarketingProgramLabel">
									<script>
									addLabel("initiateCauseMarketingProgramLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="developSpeciallyStagedEvent"
									type="checkbox">
									<span id="developSpeciallyStagedEventLabel">
									<script>
									addLabel("developSpeciallyStagedEventLabel");
									</script>
									
									</span></label>
							</div>

						</div>

					</fieldset>

					<fieldset>
						<legend>BRAND</legend>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="maintainMarketDominance"
									type="checkbox">
									<span id="maintainMarketDominanceLabel">
									<script>
									addLabel("maintainMarketDominanceLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="improveBusinessNameBrand"
									type="checkbox">
									<span id="improveBusinessNameBrandLabel">
									<script>
									addLabel("improveBusinessNameBrandLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="establishorReestablishBusinessImage"
									type="checkbox">
									<span id="establishorReestablishBusinessImageLabel">
									<script>
									addLabel("establishorReestablishBusinessImageLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="createPentUpDemand" type="checkbox">
									<span id="createPentUpDemandLabel">
									<script>
									addLabel("createPentUpDemandLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="increaseMarketShare" type="checkbox">
									<span id="increaseMarketShareLabel">
									<script>
									addLabel("increaseMarketShareLabel");
									</script>
									
									</span></label>
							</div>

						</div>
						<div class="form-group">

							<div class="checkbox">
								<label><input name="other" type="checkbox"> 
									<span id="otherLabel">
									<script>
									addLabel("otherLabel");
									</script>
									
									</span>
								</label>
							</div>
							<div>
								<input  maxlength="50" name="otherText" type="text" onClick="this.setSelectionRange(0, this.value.length)" class="form-control input-medium"
									value="">
							</div>

						</div>

					</fieldset>
					
<div style="padding-bottom: 2%;"></div> <!-- include space before buttons -->

					
	<input type="hidden" id="introduceNewDepartmentSortOrderStr"  value="" name="introduceNewDepartmentSortOrderStr" />
	
	<input type="hidden" name="featureSpecificProductsSortOrderStr" value=""  />
	<input type="hidden" name="callAttentiontoBrandsPrivateLabelsCarriedSortOrderStr" value="" />
	<input type="hidden" name="promoteOffPriceItemsServicesSortOrderStr" value="" />

	<input type="hidden" name="retainCurrentConsumersSortOrderStr" value="" />
	<input type="hidden" name="increaseCustomerVisitsSortOrderStr" value="">
	<input type="hidden" name="increaseTrafficLeadCallsSortOrderStr" value="" />
	<input type="hidden" name="expandTargetConsumersSortOrderStr" value="" />
	<input type="hidden" name="changeConsumerAttitudesSortOrderStr" value="" />

	<input type="hidden" name="makePromotionalEventsStrongerSortOrderStr" value="" />
	<input type="hidden" name="increaseDigitalMobileOnlineResponseSortOrderStr" value="" />
	<input type="hidden" name="developAQuarterlySpikeSortOrderStr"  value="" />
	<input type="hidden" name="developDatabaseMarketingSortOrderStr" value="">
	<input type="hidden" name="initiateCauseMarketingProgramSortOrderStr" value="" />
	<input type="hidden" name="developSpeciallyStagedEventSortOrderStr" value="" />

	<input type="hidden" name="maintainMarketDominanceSortOrderStr" value="" />
	<input type="hidden" name="improveBusinessNameBrandSortOrderStr" value="" />
	<input type="hidden" name="establishorReestablishBusinessImageSortOrderStr" value="" />
	<input type="hidden" name="createPentUpDemandSortOrderStr" value="" />
	<input type="hidden" name="increaseMarketShareSortOrderStr" value="" />
	
	<input type="hidden" name="otherSortOrderStr" value=""/>
	<input type="hidden" name="utilizeCoopVendorDollarsSortOrderStr" value=""/>				
					
					
					
					
					<input type="hidden" id="nextPage"
						value="redirect:/ClientObjectivesOnePageTwo?ID=2"
						name="nextPage" /> 
						<input type="hidden" id="previousPage"
						value="redirect:/MarketPlaceCompetitionPage?ID=2"
						name="previousPage" /> 
						<input type="hidden" id="publishPage"
						value="redirect:/Publish?ID=2"
						name="publishPage" /> 
						
						<input type="hidden" id="wizardId"
						value="2" name="wizardId" /> <input
						type="hidden" id="wizarddataid"
						value="" name="wizarddataid" /> <input
						name="next" type="submit" value="Next" class="btn btn-primary"
						style="background-color: #C0B879;" /> <input name="publish"
						type="submit" value="Publish" class="btn btn-primary"
						style="background-color: #C0B879;" /> <input name="previous"
						value="Previous" type="submit" class="btn btn-primary"
						style="background-color: #C0B879;" />
				</fieldset>
			</form>
			<div class="container" style="padding-top: 2%;">

				<div class="progress">
					<div class="progress-bar" role="progressbar" aria-valuenow="7"
						aria-valuemin="0" aria-valuemax="100"
						style="width: 16%; background-color: #C0B879;">16%</div>
				</div>
			</div>


		</div>

	</div>




	<!-- JavaScript files-->
	<script
		src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>

	<script
		src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.6/umd/popper.min.js"
		integrity="sha384-wHAiFfRlMFy6i5SRaxvfOCifBUQy1xHdJ/yoi7FRNXMRBu5WHdZYu1hA6ZOblgut"
		crossorigin="anonymous"></script>
	<script
		src="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/js/bootstrap.min.js"
		integrity="sha384-B0UglyR+jN6CkvvICOB2joaf5I4l3gm9GU6Hc1og6Ls7i6U/mkkaduKaBhlAXv9k"
		crossorigin="anonymous"></script>

	<script>
		/*<![CDATA[*/
		$(function() {
			// Store
            sessionStorage.setItem("ID", 2);
			$("#headerId").load("header.html");
		});
		/*]]>*/
	</script>





</body>
</html>
