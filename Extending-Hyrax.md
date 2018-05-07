## Setup

### (OPTIONAL) Save your current changes

If you have changes in your current branch -- you can check on this via `git status` -- you'll want to save those before starting this lesson (which uses a separate branch):

 * `git checkout -b work_in_progress`
 * `git add .`
 * `git commit -m 'checkpoint before beginning extending hyrax lesson'`

### Check out working branch

`git checkout lesson_1_start`

> NOTE: If you make experimental changes and want to get back to the minimal code state necessary to run this lesson, you can check the starting code out again using:  
`git checkout lesson_1_start`

## Warm Up: Adding a Metadata Field

  1. Add the field to the feature spec; in `spec/features/create_work_spec.rb`:
```ruby
click_link("Additional fields")
fill_in "Year", with: "2005"
```
  2. Add `:year` to model's unit tests; in `spec/models/work_spec.rb`:
```ruby
require 'rails_helper'

RSpec.describe Work do
  subject(:work) { described_class.new(year: ['2018']) }

  it { expect(work).to have_attributes(year: a_collection_containing_exactly('2018')) }
end
```
  3. Add `#year` to the model; in `app/models/work.rb`:
```ruby
  property :year, predicate: "http://www.europeana.eu/schemas/edm/year"
``` 
  4. Add `:year` to the form unit tests; in `spec/forms/hyrax/work_form.rb`:
```ruby
  it "has the expected terms" do
    expect(form.terms).to include(:title)
    expect(form.terms).to include(:year)
  end
```
  5. Add `:year` to the form's fields; in `app/forms/hyrax/work_form.rb`:
```ruby
self.terms += [:resource_type, :year] 
```

## Design Patterns in Hyrax (Beyond MVC)

* Form Objects
  * Provide a pseudo-model (Delegator) to handle form input;
  * See: [Hydra::Editor](https://github.com/samvera/hydra-editor);
  * Extend to:
    * configure form fields;
    * transform values.
  * Try:
    * `form.required_fields`
    * `form.primary_terms`
    * `form.secondary_terms`
    * `form.class.model_attributes(ActionController::Parameters.new(year: ['1999']))`
* Presenters
  * Encapsulate logic for displaying models;
  * Avoid bloated, multi-responsibility view helpers;
  * Interact with data cached model data;
  * Extend to
  * E.g. A presenter with a custom citation: https://github.com/curationexperts/mahonia/blob/master/app/presenters/hyrax/etd_presenter.rb#L7-L11
  * Commonly customized: `WorkShowPresenter`.
* Indexers
  * Generate JSON for indexing;
  * Set per-Work type with `Work.indexer`;
  * See: [ActiveFedora::IndexingService](https://www.rubydoc.info/github/projecthydra/active_fedora/ActiveFedora/IndexingService);
  * Extend to:
     * add or transform data for Solr indexing (e.g. [IndexesThumbnails](https://github.com/samvera/hyrax/blob/bbec0dbd32af599b4ed80fac23130b3b4cb93433/app/services/hyrax/indexes_thumbnails.rb);
     * implement complex/nested indexing behavior.
  * Try:
     * `Work.indexer.new(work).generate_solr_document`
     * `work.to_solr`
* Other Key Interfaces:
  * [Ability](https://github.com/CanCanCommunity/cancancan/wiki/Defining-Abilities)
    * Hyrax -> Hydra Head -> Blacklight Access Controls -> CanCanCan
  * [SearchBuilders](https://www.rubydoc.info/gems/blacklight/Blacklight/SearchBuilder)
    * [Example exercise](https://samvera.github.io/touring_samvera_index.html#slide-68)
  * [Renderers](https://github.com/samvera/hyrax/blob/bbefabda2a10795d374a386a9859bf6aad900f40/app/renderers/hyrax/renderers/date_attribute_renderer.rb#L6-L8)

## Extending the Actor Stack

The "Actor Stack" is a series of handlers (called "Actors") which manage the create/update/destroy processes. The stack provides a home, outside of the controller for these processes. It is an evolution from an [older approach](https://github.com/samvera/sufia/blob/6.x-stable/sufia-models/app/actors/sufia/generic_file/actor.rb) that defined a single "Actor" to for each work type.

### What does an actor do?

Each actor has a `#next_actor` attribute (passed to the initializer) and must respond to three public methods:

  * `#create(env)`
  * `#update(env)`
  * `#destroy(env)`

Each of these may do the following, in any order:

  * perform some work;
  * mutate the environment (`env`);
  * call the same method name for the next actor (e.g. `next_actor.create(env)`);
  * return a boolean (`false` to indicate an errored state).

### Reasoning about the stack (or what happens when I call into the actor stack?)

The default stack is defined at [Hyrax::CurationConcern.actor_factory](https://github.com/samvera/hyrax/blob/master/app/services/hyrax/default_middleware_stack.rb)

  * How can I understand the order of operations and where to insert a new actor?
  * How are errors handed?

### Customizing the Actors

The actors and their order can be customized by calling `#use`, `#`, or Hyrax::CurationConcern.actor_factory.use Hyrax::Actors::DataciteActor

### **Exercise**: Customizing Actor Behavior

  * **Insert Actor behavior to cast all titles to [title case](https://apidock.com/rails/String/titleize) on create/update**.
    * _hint: try this in `Hyrax::Actors::WorkActor`_
  * **Add an Actor that enqueues a job to assign an `#identifier` on create**.
    * Only enqueue the job if the work save succeeds;
    * You can use `SecureRandom.uuid` to generate the id, but imagine this is an [external identifier registry](https://github.com/curationexperts/mahonia/blob/master/app/jobs/datacite_register_job.rb).
  * Time Allowing:
    * Add an actor that blocks `#create` for all objects not titled `"Abracadabra"`.
    * Add an actor that fails everything (but calls the stack as expected), try inserting it in various places in the stack.