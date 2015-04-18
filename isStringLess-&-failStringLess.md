[StringLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		String referenceA = "a.abb";
		String referenceB = "a.abc";
		try
		{
			if(checker.isStringLess(this, referenceA, referenceB))
			{
				failer.failStringLess(this, "referenceA", "referenceB");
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
	public void testComparableLessFailMessage() {
		String referenceA = "a.abb";
		String referenceB = "a.abc";
		try
		{
			if(checker.isStringLess(this, referenceA, referenceB))
			{
				failer.failStringLess(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testComparableLessNoFail() {
		String referenceA = "a.abc";
		String referenceB = "a.abb";
		if(checker.isStringLess(this, referenceA, referenceB))
		{
			failer.failStringLess(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringLessTest.testComparableLessFailMessage: String 'referenceA'(a.abb) is less than String 'referenceB'(a.abc). Extra info goes here.*

*StringLessTest.testComparableLessFailNoMessage: String 'referenceA'(a.abb) is less than String 'referenceB'(a.abc).*
