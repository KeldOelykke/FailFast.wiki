[ObjectNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		Object referenceA = null;
		Object referenceB = new Object();
		try
		{
			if(checker.isObjectNotEquals(this, referenceA, referenceB))
			{
				failer.failObjectNotEquals(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;


		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailMessage() {
		Object referenceA = new Object();
		Object referenceB = new Object();
		try
		{
			if(checker.isObjectNotEquals(this, referenceA, referenceB))
			{
				failer.failObjectNotEquals(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNotEqualsNoFail() {
		Object referenceA = new Object();
		Object referenceB = referenceA;
		if(checker.isObjectNotEquals(this, referenceA, referenceB))
		{
			failer.failObjectNotEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ObjectNotEqualsTest.testObjectNotEqualsFailNoMessage: Object 'referenceA'(null) is NOT equal to object 'referenceB'(java.lang.Object@6946a317).*

*ObjectNotEqualsTest.testObjectNotEqualsFailMessage: Object 'referenceA'(java.lang.Object@1c7d7100) is NOT equal to object 'referenceB'(java.lang.Object@6f85c59c). Extra info goes here.*
