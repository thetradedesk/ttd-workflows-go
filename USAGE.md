<!-- Start SDK Example Usage [usage] -->
```go
package main

import (
	"context"
	ttdworkflows "github.com/thetradedesk/ttd-workflows-go"
	"github.com/thetradedesk/ttd-workflows-go/models/components"
	"log"
	"os"
)

func main() {
	ctx := context.Background()

	s := ttdworkflows.New(
		ttdworkflows.WithSecurity(os.Getenv("WORKFLOWS_TTD_AUTH")),
	)

	res, err := s.AdGroups.Create(ctx, &components.AdGroupCreateWorkflowInputWithValidation{
		PrimaryInput: components.AdGroupCreateWorkflowPrimaryInput{
			IsEnabled:   ttdworkflows.Pointer(false),
			Description: ttdworkflows.Pointer("twine from gosh poor safely editor astride vice lost and"),
			Budget: &components.AdGroupWorkflowBudgetInput{
				AllocationType:                  components.AllocationTypeMaximum.ToPointer(),
				BudgetInAdvertiserCurrency:      ttdworkflows.Pointer[float64](3786.02),
				BudgetInImpressions:             ttdworkflows.Pointer[int64](783190),
				DailyTargetInAdvertiserCurrency: ttdworkflows.Pointer[float64](9747.02),
				DailyTargetInImpressions:        ttdworkflows.Pointer[int64](985999),
			},
			BaseBidCPMInAdvertiserCurrency: ttdworkflows.Pointer[float64](3785.04),
			MaxBidCPMInAdvertiserCurrency:  ttdworkflows.Pointer[float64](7447.3),
			AudienceTargeting: &components.AdGroupWorkflowAudienceTargetingInput{
				AudienceID: &components.StringWorkflowsOptional{
					Value: ttdworkflows.Pointer("<value>"),
				},
				AudienceAcceleratorExclusionsEnabled: ttdworkflows.Pointer(true),
				AudienceBoosterEnabled:               ttdworkflows.Pointer(true),
				AudienceExcluderEnabled:              ttdworkflows.Pointer(true),
				AudiencePredictorEnabled:             ttdworkflows.Pointer(false),
				CrossDeviceVendorListForAudience: []int{
					107263,
				},
				RecencyExclusionWindowInMinutes: ttdworkflows.Pointer[int](90062),
				TargetTrackableUsersEnabled:     ttdworkflows.Pointer(true),
				UseMcIDAsPrimary:                ttdworkflows.Pointer(true),
			},
			RoiGoal: &components.AdGroupWorkflowROIGoalInput{
				MaximizeReach:               ttdworkflows.Pointer(true),
				MaximizeLtvIncrementalReach: ttdworkflows.Pointer(false),
				CpcInAdvertiserCurrency:     ttdworkflows.Pointer[float64](2280.31),
				CtrInPercent:                nil,
				NielsenOTPInPercent:         ttdworkflows.Pointer[float64](5175.21),
				CpaInAdvertiserCurrency:     ttdworkflows.Pointer[float64](2544.37),
				ReturnOnAdSpendPercent:      ttdworkflows.Pointer[float64](8201.47),
				VcrInPercent:                ttdworkflows.Pointer[float64](4846.08),
				ViewabilityInPercent:        nil,
				VcpmInAdvertiserCurrency:    ttdworkflows.Pointer[float64](4649.53),
				CpcvInAdvertiserCurrency:    ttdworkflows.Pointer[float64](313.95),
				MiaozhenOTPInPercent:        ttdworkflows.Pointer[float64](4704.1),
				NewBuyerTargetValue:         ttdworkflows.Pointer[int](287261),
			},
			AssociatedBidLists: []components.AdGroupWorkflowAssociateBidListInput{
				components.AdGroupWorkflowAssociateBidListInput{
					BidListID:             "<id>",
					IsEnabled:             ttdworkflows.Pointer(false),
					IsDefaultForDimension: ttdworkflows.Pointer(true),
				},
			},
			CreativeIds: nil,
			CustomLabels: []string{
				"<value 1>",
				"<value 2>",
			},
			OwnedBidLists: []components.AdGroupCreateWorkflowOwnedBidListInput{
				components.AdGroupCreateWorkflowOwnedBidListInput{
					Name:           ttdworkflows.Pointer("<value>"),
					AdjustmentType: components.BidListAdjustmentTypeInclusion.ToPointer(),
					ResolutionType: components.MultipleMatchResolutionTypeApplyMinimumAdjustment.ToPointer(),
					Dimensions:     nil,
					BidLines: []components.BidLineCreateInput{
						components.BidLineCreateInput{
							AdFormatID:                  ttdworkflows.Pointer("<id>"),
							DomainFragment:              ttdworkflows.Pointer("<value>"),
							UniversalCategoryTaxonomyID: ttdworkflows.Pointer("<id>"),
							Browser:                     components.BrowserFirefox.ToPointer(),
							BrowserID:                   components.BrowserInputWebView.ToPointer(),
							CarrierID:                   ttdworkflows.Pointer("<id>"),
							DeviceModelID:               ttdworkflows.Pointer[int](619516),
							DeviceType:                  components.DeviceTypeHomeAssistant.ToPointer(),
							GeoSegmentID:                ttdworkflows.Pointer("<id>"),
							HourOfWeek:                  ttdworkflows.Pointer[int](196853),
							LanguageID:                  nil,
							OsName:                      ttdworkflows.Pointer("<value>"),
							PrivateContractID:           ttdworkflows.Pointer("<id>"),
							RecencyWindowInMinutes: &components.Int32Range{
								Min: ttdworkflows.Pointer[int](310003),
								Max: ttdworkflows.Pointer[int](830650),
							},
							RenderingContext: components.RenderingContextMobileOptimizedWeb.ToPointer(),
							SupplyVendorID:   ttdworkflows.Pointer("<id>"),
							TemperatureBucketInCelsius: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](5300.13),
								Max: ttdworkflows.Pointer[float64](6724.65),
							},
							AdsTxtSellerType:  components.AdsTxtSellerTypeUnauthorized.ToPointer(),
							VideoMutedState:   components.VideoMutedStateSometimesAutoMuted.ToPointer(),
							VideoPlaybackType: components.VideoPlaybackTypeInterstitialSliderFloating.ToPointer(),
							VideoPlayerSize:   components.VideoPlayerSizeUnknown.ToPointer(),
							VideoQuality:      components.VideoQualityProsumer.ToPointer(),
							VideoSkippability: components.VideoSkippabilityUnknown.ToPointer(),
							FactualProximityTarget: &components.FactualProximityTargetInput{
								TargetingCodeID: ttdworkflows.Pointer[int](805010),
								DesignID:        ttdworkflows.Pointer[int](285917),
							},
							ImpressionPlacementValue: nil,
							VideoTruthScoreRange: &components.DecimalRange{
								Min: nil,
								Max: ttdworkflows.Pointer[float64](6170.87),
							},
							VideoViewabilityScoreRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](8523.19),
								Max: ttdworkflows.Pointer[float64](694.2),
							},
							DisplayViewabilityScoreRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](3048.15),
								Max: ttdworkflows.Pointer[float64](8769.98),
							},
							Peer39LanguageID:                     ttdworkflows.Pointer("<id>"),
							DoubleVerifyBotAvoidanceCategory:     components.DoubleVerifyBotAvoidanceFraudNoAds.ToPointer(),
							ContextualAppCategoryID:              ttdworkflows.Pointer("<id>"),
							PublisherID:                          ttdworkflows.Pointer("<id>"),
							IntegralViewabilityCategoryID:        ttdworkflows.Pointer("<id>"),
							IntegralViewabilityCategory:          components.IntegralViewabilityInputInView70.ToPointer(),
							IntegralVideoViewabilityCategoryID:   ttdworkflows.Pointer("<id>"),
							IntegralVideoViewabilityCategory:     components.IntegralVideoViewabilityInputInView60.ToPointer(),
							DoubleVerifyViewabilityCategory:      components.DoubleVerifyDisplayViewabilityTop50.ToPointer(),
							DoubleVerifyVideoViewabilityCategory: components.DoubleVerifyVideoViewabilityViewability60.ToPointer(),
							Peer39ViewabilityCategoryID:          ttdworkflows.Pointer("<id>"),
							Peer39ViewabilityCategory:            components.Peer39ViewabilityInputTop80.ToPointer(),
							VideoCompletionRateScoreRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](2081.25),
								Max: ttdworkflows.Pointer[float64](547.05),
							},
							InternetConnectionInput:         components.InternetConnectionTypeInputCellularNetwork4G.ToPointer(),
							InternetConnectionTypeID:        components.InternetConnectionTypeInputUnknown.ToPointer(),
							InternetConnection:              components.InternetConnectionTypeCellularNetworkUnknown.ToPointer(),
							RtbAsiaPageQualityCategory:      components.RTBAsiaViewabilityBlockModerateAndHighRisk.ToPointer(),
							RtbAsiaVideoPageQualityCategory: components.RTBAsiaViewabilityBlockModerateAndHighRisk.ToPointer(),
							SupplyPathOptimizationListID:    ttdworkflows.Pointer[int](974702),
							MarketType:                      components.MarketTypeBidListPmpNotSpecified.ToPointer(),
							WeatherCondition:                components.WeatherConditionWind.ToPointer(),
							FrequencyAdjustment: &components.FrequencyAdjustmentInput{
								CounterID: ttdworkflows.Pointer("<id>"),
								TimesShown: &components.Int32Range{
									Min: ttdworkflows.Pointer[int](800683),
									Max: ttdworkflows.Pointer[int](874268),
								},
							},
							SellerDomain:                ttdworkflows.Pointer("<value>"),
							DigitalOutOfHomeVenueTypeID: ttdworkflows.Pointer("<id>"),
							NativePlacementType:         components.NativePlacementTypeInFeed.ToPointer(),
							NativeContextType:           components.NativeContextTypeArticle.ToPointer(),
							IdiosyncraticSegment:        components.IdiosyncraticSegmentLightTvViewers2.ToPointer(),
							TencentPageQualityCategory:  components.TencentPageQualityInputBlockHighRisk.ToPointer(),
							DomainClassID:               ttdworkflows.Pointer[int](659746),
							GeofenceThirdPartyDataAndBrand: &components.GeofenceThirdPartyDataAndBrandInput{
								DataID:  ttdworkflows.Pointer[int64](434109),
								BrandID: nil,
							},
							GenreID:             ttdworkflows.Pointer("<id>"),
							Livestream:          components.LivestreamNotLive.ToPointer(),
							ProductionQuality:   components.ProductionQualityUnknown.ToPointer(),
							ProductionQualityID: components.ProductionQualityInputProsumer.ToPointer(),
							ContentRatingID:     ttdworkflows.Pointer("<id>"),
							ContentDuration:     components.ContentDurationBetween90And105Minutes.ToPointer(),
							QualityScoreRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](3537.75),
								Max: nil,
							},
							AtmosphericCondition:        components.AtmosphericConditionLow.ToPointer(),
							MarketplaceID:               ttdworkflows.Pointer("<id>"),
							AudienceReachPercentageTier: components.AudienceReachPercentageTierUnknown.ToPointer(),
							ContentTransparency:         components.ContentTransparencyNonTransparent.ToPointer(),
							FullReferrerURL:             components.FullReferrerURLUnknown.ToPointer(),
							LikelyRefreshRate:           components.LikelyRefreshRateUnder15.ToPointer(),
							Rewarded:                    components.RewardedIsRewarded.ToPointer(),
							FeedID:                      ttdworkflows.Pointer[int](254437),
							LiveEventID:                 ttdworkflows.Pointer("<id>"),
							LiveEventTypeID:             ttdworkflows.Pointer("<id>"),
							ExtendedZipCodeGroupSegmentThirdPartyDataID: ttdworkflows.Pointer[int64](484608),
							ContentLanguageID: nil,
							AdToContentRatioRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](4649.53),
								Max: ttdworkflows.Pointer[float64](313.95),
							},
							AdsInViewRange: &components.DecimalRange{
								Min: ttdworkflows.Pointer[float64](4704.1),
								Max: nil,
							},
							BidAdjustment:         ttdworkflows.Pointer[float64](9049.5),
							VolumeControlPriority: components.VolumeControlPriorityTwo.ToPointer(),
							MaxBid:                ttdworkflows.Pointer[float64](3435.49),
						},
					},
					Source:            components.BidListSourceUser.ToPointer(),
					AssociateBehavior: components.BidListAssociateBehaviorAssociateAndEnable.ToPointer(),
					DimensionConfig: &components.BidListDimensionOptionsInput{
						Geo: &components.GeoBidListOptionsInput{
							LocationContextType: components.LocationContextTypeInputRealtime.ToPointer(),
						},
					},
					IsDefaultForDimension: ttdworkflows.Pointer(false),
				},
			},
			Name:                                    ttdworkflows.Pointer("<value>"),
			Channel:                                 components.AdGroupChannelDisplay,
			FunnelLocation:                          components.AdGroupFunnelLocationConsideration,
			MarketType:                              components.MarketTypeInputPrivateMarketOnly.ToPointer(),
			ProgrammaticGuaranteedPrivateContractID: ttdworkflows.Pointer("<id>"),
			IncludeDefaultsFromCampaign:             ttdworkflows.Pointer(false),
		},
		CampaignID: ttdworkflows.Pointer("<id>"),
		AdvancedInput: &components.AdGroupWorkflowAdvancedInput{
			KoaOptimizationSettings: &components.AdGroupWorkflowKoaOptimizationSettingsInput{
				AreFutureKoaFeaturesEnabled: ttdworkflows.Pointer(false),
				PredictiveClearingEnabled:   ttdworkflows.Pointer(false),
			},
			ComscoreSettings: &components.AdGroupWorkflowComscoreSettingsInput{
				IsEnabled:    false,
				PopulationID: nil,
				DemographicMemberIds: []int{
					959580,
					236376,
				},
				MobileDemographicMemberIds: []int{
					664689,
					827980,
					21321,
				},
			},
			ContractTargeting: &components.AdGroupWorkflowContractTargetingInput{
				AllowOpenMarketBiddingWhenTargetingContracts: ttdworkflows.Pointer(true),
			},
			DimensionalBiddingAutoOptimizationSettings: [][]components.DimensionalBiddingDimensions{
				[]components.DimensionalBiddingDimensions{},
				[]components.DimensionalBiddingDimensions{},
			},
			IsUseClicksAsConversionsEnabled:  ttdworkflows.Pointer(false),
			IsUseSecondaryConversionsEnabled: ttdworkflows.Pointer(false),
			NielsenTrackingAttributes: &components.AdGroupWorkflowNielsenTrackingAttributesInput{
				EnhancedReportingOption: components.EnhancedNielsenReportingOptionsInputSite.ToPointer(),
				Gender:                  components.TargetingGenderInputMale,
				StartAge:                components.TargetingStartAgeInputTwentyFive,
				EndAge:                  components.TargetingEndAgeInputSeventeen,
				Countries: []string{
					"<value 1>",
					"<value 2>",
					"<value 3>",
				},
			},
			NewFrequencyConfigs: []components.AdGroupWorkflowNewFrequencyConfigInput{
				components.AdGroupWorkflowNewFrequencyConfigInput{
					CounterName:            nil,
					FrequencyCap:           ttdworkflows.Pointer[int](375286),
					FrequencyGoal:          ttdworkflows.Pointer[int](534735),
					ResetIntervalInMinutes: ttdworkflows.Pointer[int](788122),
				},
			},
			InventoryTargeting: &components.AdGroupWorkflowInventoryTargetingInput{
				DealGroupIdsToInclude: []string{
					"<value 1>",
					"<value 2>",
					"<value 3>",
				},
				DealGroupIdsToExclude: []string{
					"<value 1>",
					"<value 2>",
					"<value 3>",
				},
				DealIdsToExclude: []int64{
					117039,
					278677,
					217940,
				},
				DealIdsToInclude:      nil,
				IncludeDefaultOnDeals: ttdworkflows.Pointer(true),
			},
			IsNonDecisioned: ttdworkflows.Pointer(true),
			Flights: []components.AdGroupWorkflowFlightInput{
				components.AdGroupWorkflowFlightInput{
					AllocationType:                  components.AllocationTypeMaximum.ToPointer(),
					BudgetInAdvertiserCurrency:      ttdworkflows.Pointer[float64](4070.96),
					BudgetInImpressions:             ttdworkflows.Pointer[int64](901477),
					DailyTargetInAdvertiserCurrency: ttdworkflows.Pointer[float64](5847.35),
					DailyTargetInImpressions:        ttdworkflows.Pointer[int64](257517),
					CampaignFlightID:                874887,
				},
			},
			CallerSource: ttdworkflows.Pointer("<value>"),
		},
		ValidateInputOnly: ttdworkflows.Pointer(true),
	})
	if err != nil {
		log.Fatal(err)
	}
	if res.AdGroupPayload != nil {
		// handle response
	}
}

```
<!-- End SDK Example Usage [usage] -->