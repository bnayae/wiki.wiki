# Declarative page & navigation

Taking `OnBoardingScreensRaw` as a representative sample.
Journeys at WeKnow are structured in a declarative definition.

Each journey phase is declared within `<OnBoardingIntroScreens ...>` as a route-aware component.
While `nextRouting` defines the strategy of moving to the next phase.
It can be simple as `nextRouting={{ semanticRoute: NavKeys.EntityKind }}` where `EntityKind` is the next semantic route phase.
Or with a logic like the following (routing according to a state).

``` ts
nextRouting={{
          semanticRoute: () => {
            if (isSelfEmployee) return NavKeys.EduCV;
            return NavKeys.AnalystExpertise;
          }
        }}
```
## Get started

- Create a folder for the business flow
![image](https://user-images.githubusercontent.com/3382669/175814186-bcd35fe1-d103-4a8f-be43-4f411ef2da34.png)

- Create `enum NavKeys` for the screen's keys.  
  Each screen in the flow will have its own key.

- Create a [locale namespace](https://app.i18nexus.com/) following the `order@products@product-name` convention.  
  - Namespace's structure should have the following entries:
    - `screens` for screen-level localization.
    - `form` for formation-level localization.
  - Add the namespace to `orderLocales.ts`

- Add Routing screen (under screens folder)
  - `ProductNameScreens.tsx` is responsible to encapsulate the product screens flow
  - Register it at 'ProductsScreens.tsx` or `VerticalScreens.ts` (under `@order/screens`)


- Add sub-screens (each screen within a folder under the screens folder)
  - Screens structure is built from:
    - `XxxScrean.ts` which responsible for page level filtering (when using virtual route it's important to avoid rendering & logic execution while the screen is hidden).
    - `XxxScreenStyled.ts` responsible for the styling.
    - `XxxScreenRaw.ts` responsible for the `JSX`.

- Create an entry page (landing page) if needed.
  - Add the page path to `isJourney` under `ShellLayoutRaw.cs`.


# ----------------------------------------------------------
For example, a semantic page may represent a form.
In this case, all you have to do is set the form schema & optionally some options.

```ts
export const WebPresentScreen = ({ ...props }: IScreenProps) => {
  return <FormStageScreen {...props} schema={webPresentSchema} />;
};
```

```ts
export const ProductTypeScreenRaw = ({ ...props }: IScreenProps) => {
  type IContract = z.infer<typeof productTypeSchema>;

  const options = useMemo<IFieldsOptionsType<IContract>>(
    () => ({
      productType: {
        type: FieldType.choices,
        labelOptions: 'hide',
      },
    }),
    []
  );

  return (
    <FormStageScreen
      {...props}
      subTitleFlow="column"
      schema={productTypeSchema}
      columnsCount={1}
      fieldsOptions={options}
      // pageJustify={JustifyOptions.center}
    />
  );
};
```
In the LinkedIn auth case, it may represent a more generic semantic page you can depend on `WJourneyPage` which handles the route filtering & set component implementation as its children.

```ts
export const SampeScreen= styled(SampeScreenRaw)`
  display: grid;
  ...
`;

export const SampeScreenRaw = ({
  semanticRoute,
  navKey,
  locale,
  entryScreen,
  pageLocaleParameters,
  ...props
}: IPageLightProps) => {
  const stageLocale = useLocaleOrPath(locale, navKey);

  return (
    <WJourneyPage<never>
      {...props}
      navKey={navKey}
      localeParameters={pageLocaleParameters}
      localeOrPath={stageLocale}
    >
    <div>todo: whatever the component do</div>
   </WJourneyPage>
  );
};
```

`WPageFilter` will do the routing magic.

```ts
export const WJourneyPageRaw = <T extends CollectionConstraint<T> = never>({...}: IWJourneyPagePrams<T>) => {
  const { isReady } = useWRouter();
  const { semanticRoute } = useRoutingInfo();

  const hasChildren = children != null;
  const cls = `${appendDeviceClass(className)}${
    hasChildren ? '' : ' no-children'
  } page`;

  return (
    <WPageFilter navKey={navKey} {...other}>
      <div className={cls}>
        <WTitleArea className="page-header" localeOrPath={locale} ...  />
        {children && (
          <div className={appendDeviceClass('page-content')}>
            {hasChildren && (
              <WLoading loading={loading} justify="center">
                <>{children}</>
              </WLoading>
            )}
          </div>
        )}

        <WFooter<T> className="page-footer" actions={actions} nextRouting={nextRouting} ...  />
        <WDevView devData={devData} locale={locale} />
      </div>
    </WPageFilter>
  );
};

```

